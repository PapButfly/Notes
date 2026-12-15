### 前言

nvm 是 linux 安装和管理 nodejs 的工具

### 开始

#### 一、安装 nvm

```bash
curl -x http://代理host:ports -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
```

打开配置文件查看，一般是 `~/.bashrc`，也可能是其他的

- `~/.bash_profile`
- `~/.zshrc`
- `~/.profile`

```bash
# 查看，可以看到最后出现了 nvm 相关 export
vim ~/.bashrc
# 在最后追加镜像
export NVM_NODEJS_ORG_MIRROR=https://npmmirror.com/mirrors/node
```

#### 二、使用 nvm 安装 node.js

查看可安装版本与安装

```bash
# 查看可安装
nvm ls-remote | grep -i 24.23
# 安装（默认安装最新稳定版）
nvm install 24
```

配置 nodejs 镜像

```bash
# ~/.bashrc 最后追加镜像
export NVM_NPM_MIRROR=https://npmmirror.com/mirrors/npm
```

