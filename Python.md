> 基于ubuntu环境

安装`pip`
```powershell
sudo apt install python3-pip
```

有时候执行上面的命令可能会遇到下面的异常提示
```powershell
Reading package lists... Done
Building dependency tree
Reading state information... Done
Package python3-pip is not available, but is referred to by another package.
This may mean that the package is missing, has been obsoleted, or
is only available from another source
```

这个问题的原因是ubuntu的/etc/apt/source.list中的源比较旧了，需要更新一下，更新方法

```powershell
sudo apt-get -y update
```
更新完之后，再执行之前的安装命令即可

在利用`pip`安装其他库的时候，可能会遇到numpy版本不合适的报错，可对其进行升级以解决问题。
```powershell
pip install --upgrade pip
```

