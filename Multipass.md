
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