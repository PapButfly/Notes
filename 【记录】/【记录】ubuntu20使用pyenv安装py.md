## 前言

pyenv 是 linux 安装和管理 python 安装的工具；安装某一版本的 py 原理是从源码编译，所以必须有一些**编译环境**才能进行。

不同版本的系统环境所需可能不同，这里以 **Ubuntu 20.04** 为例子

## 开始

### 一、安装 pyenv

由于安装命令本身就是跳转到特定域名安装，去 `raw.githubusercontent.com` 下载具体的安装文件，而国内网络连接不佳

```bash
# base
curl https://pyenv.run | bash
# 自身代理
curl -x http://你的代理地址:端口 https://pyenv.run | bash
# 镜像代理
curl -L https://ghproxy.net/https://raw.githubusercontent.com/pyenv/pyenv-installer/master/bin/pyenv-installer | bash
```

### 二、所需环境

一次性安装 `gcc`、`make` 以及 Python 编译所需的各种开发库

```bash
sudo apt update -y
sudo apt install -y make build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev \
libffi-dev liblzma-dev
```

如果前面没有安装环境就 install 的，可以清理下缓存（不清一般也没问题）

```bash
rm -rf ~/.pyenv/cache/*
rm -rf /tmp/python-build.*
```

### 三、安装 py

可以查看可以安装哪些版本，比如查看下 3.12 有哪些版本

```bash
pyenv install -l/--list | grep -i 3.12
```

然后就可以**下载**然后**设为全局版本**

```bash
# 安装（默认安装 3.12 最新版）
pyenv install 3.12
# 使用某版本
pyenv global 3.12.4
# 查看版本
python -V
```

