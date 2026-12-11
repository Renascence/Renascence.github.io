---
title: Codeup + 阿里云 ECS 的 CI/CD 实践
date: 2026-12-11 13:07:05
tags: ci/cd 阿里云 nextjs pm2
---

先吐槽一句阿里云 ECS 的定价：第一年 99，第二年 300 多，第三年 600 多。老机器不打算续费了，正好趁迁移到新的 99 元服务器，把部署流程也一起重做一遍。

## 之前的部署方式

Codeup 流水线跑完之后，直接 SSH 到服务器上执行脚本：拉最新代码 → 安装依赖 → 打包 → `systemctl restart` 重启服务。

问题很明显——构建这一步压在了生产机上。`npm install` 和 `next build` 期间 CPU、内存被吃满，服务响应肉眼可见地变慢，一次发布的中断时长完全取决于机器性能，机器越差拖得越久。

## 现在的部署方式

把构建挪进流水线，服务器只负责接收产物：

```
Codeup 流水线
  ├─ 安装依赖
  ├─ 构建（npm run build）
  ├─ 收拢产物 → 打成 package.tgz
  └─ 推送到 ECS 主机
        └─ 解压 → pm2 重启
```

这样改有两个直接收益：

- 服务器不再拉代码、不再执行构建，发布期间的服务中断时间从「几分钟」压缩到「几秒」；
- 用 pm2 代替 systemctl，看日志、看进程状态、做进程守护都顺手得多。

## 一、流水线里的打包步骤

```bash
npm run build
npm prune --omit=dev

rm -rf output && mkdir -p output
mv .next public node_modules package.json package-lock.json next.config.ts tsconfig.json deploy output/
```

`npm prune --omit=dev` 先把 devDependencies 剔掉，避免把 webpack、typescript 这类只在构建期需要的依赖一起搬到服务器上。接着把所有运行时需要的东西收拢到 `output/` 目录，后续由流水线以这个目录为产物打成 `package.tgz` 分发到主机。

## 二、主机部署脚本

这段脚本配在流水线的「主机部署」步骤里，由 Codeup 在已关联的 ECS 上直接执行。因为测试环境和正式环境跑在同一台机器上，所以靠环境变量区分目录和端口：

```bash
#!/bin/bash
set -e

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

export APP_DIR="/home/crm/app"
export PACKAGE_PATH="/home/crm/package.tgz"
export BACKUP_DIR="/home/crm/backup"
export LOG_DIR="/home/crm/logs"
export APP_NAME="crm-app"
export APP_PORT='3000'


# 首次部署需要先解压出 deploy.sh；后续部署 deploy.sh 会自己处理
if [ ! -f "$APP_DIR/deploy/deploy.sh" ]; then
  mkdir -p $APP_DIR
  tar zxvf $PACKAGE_PATH -C $APP_DIR/
fi

cd $APP_DIR
sh deploy/deploy.sh
```

注意中间那个 `if`：它解决的是「鸡生蛋」问题——首次部署时服务器上还没有部署脚本，得先解压一次把 `deploy/deploy.sh` 放上去；之后脚本已经在机器上，就交给它自己完成后续动作。顺带一提，加载 nvm 也是必须的，非交互式 shell 里没有 nvm 环境，pm2 和 node 都找不到。

## 三、仓库内的 deploy.sh

```bash
#!/bin/bash
set -e

# 1. 删除旧版本（先离开目录，避免 process.cwd 失效）
cd /tmp
rm -rf $APP_DIR

# 2. 解压新版本
mkdir -p $APP_DIR
tar zxvf $PACKAGE_PATH -C $APP_DIR/
cd $APP_DIR
npm install-scripts approve sharp
npm install-scripts approve core-js
npm install --production

# 3. 清理 pm2 日志（按需开启）
# pm2 flush

# 4. 重启服务
pm2 startOrReload deploy/ecosystem.config.js
pm2 save

echo "部署完成"
```

几个细节值得说明：

- 第一行 `cd /tmp` 不是随便写的。如果当前工作目录就在 `$APP_DIR` 里，`rm -rf $APP_DIR` 之后 cwd 会失效，后续所有相对路径都会报错。
- 解压完补一次依赖安装，是为了让 `sharp`、`core-js` 这类带原生二进制或 postinstall 的包与服务器环境对齐。
- 用 `startOrReload` 而不是 `restart`：进程不存在时它等同于 start，存在则平滑 reload，脚本可以反复执行而不会因为「进程没启动过」失败。
- `pm2 save` 别漏，否则机器重启后进程列表会丢。

## 四、pm2 配置

```js
const path = require('path');

const APP_ROOT = process.env.APP_ROOT || '/home/crm/cicdtest';
const APP_NAME = process.env.APP_NAME || 'myapp';
const APP_PORT = process.env.APP_PORT || '3000';

const CURRENT = APP_ROOT;

module.exports = {
  apps: [
    {
      name: APP_NAME,
      cwd: CURRENT,
      script: path.join(CURRENT, 'node_modules', 'next', 'dist', 'bin', 'next'),
      args: `start -p ${APP_PORT}`,

      exec_mode: 'fork',
      instances: 1,

      autorestart: true,
      max_restarts: 10,
      min_uptime: '20s',
      max_memory_restart: '800M',
      kill_timeout: 5000,
      listen_timeout: 10000,

      env: {
        NODE_ENV: 'production',
        PORT: APP_PORT,
      },

      merge_logs: true,
      time: true,
    },
  ],
};
```

直接指向 `node_modules/next/dist/bin/next` 而不是 `npm start`，少套一层 shell，pm2 能更准确地拿到真实进程，重启和信号处理也更干净。

几个参数是踩过坑之后加的：`max_memory_restart: '800M'` 防内存泄漏把整台机器拖死；`min_uptime: '20s'` 配合 `max_restarts`，避免「启动即崩溃 → 无限重启」的死循环；`kill_timeout` 和 `listen_timeout` 给优雅退出和冷启动留出时间，不然偶尔会被误判为启动失败。

## 小结

整套流程的思路就一句话：**把构建从生产机搬到流水线，服务器只做「解压 + 重启」两件事。**
