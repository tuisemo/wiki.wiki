
查询系统镜像清单
```powershell
multipass find
```

查询已创建实例
```powershell
multipass list
```

安装实例：
```powershell
//基于ubuntu@20.04版本创建一个名为“cloudhost”的实例

multipass launch --name cloudhost 20.04
```

实现虚拟机与主机文件共享
> 由于ubuntu系统下并没有丰富的可视化操作界面，代码编辑也不是很方便。我们会希望ubuntu仅做为运行环境，具体的代码编写还是能在主机环境下完成。
> 这时候就涉及到虚拟机与主机的文件共享

例如：我们希望将主机的`D:\workspace`目录下的文件共享给虚拟机实例cloudhost

```powershell
// 挂载共享

multipass mount D:\workspace cloudhost

```

但是在win环境下，应该还需要先执行一个步骤
> 在 Windows 上，挂载默认是禁用的，因为任何对localhost( 127.0.0.1)具有 TCP 访问权限的人都可以使用 Multipass，并且通过扩展，可以访问整个文件系统。

```powershell
// 命令范例：multipass set [options] <key>=<value>

multipass set local.privileged-mounts=true
```


#### 可视化管理

我们可以将Multipass使用的管理程序更改为VirtualBox。如果我们在安装Multipass就选择了VirtualBox，那么可以跳过变更设置这一操作。
也可以执行以下命令查看当前管理程序：
```powershell
multipass get local.driver=virtualbox
```

如果不是virtualbox，则执行以下的命令进行变更：
```powershell
multipass set local.driver=virtualbox
```

**在VirtualBox 中查找Multipass 实例**

[操作指南](https://multipass.run/docs/using-virtualbox-in-multipass-windows)

当我们正常打开VirtualBox 应用，并不能看到Multipass 关联创建的实例，这是因为Multipass 作为系统帐户运行。因此要在 VirtualBox 中或通过VBoxManage命令查看实例。

必须通过PsExec -s. 在Downloads文件夹中下载并解压[PSTools.zip](https://download.sysinternals.com/files/PSTools.zip)，然后在管理 PowerShell 中运行：
```powershell
& $env:USERPROFILE\Downloads\PSTools\PsExec.exe -s -i $env:VBOX_MSI_INSTALL_PATH\VirtualBox.exe
```

