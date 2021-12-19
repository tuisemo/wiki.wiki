
### 合并
合并`develop`分支到`master`分支
> 我们希望合并完的develop和master均处于同一条线上的同一个节点
```JavaScript
// 切换到待合并分支
git checkout develop

// 执行对目标分支的rebase操作
git rebase master

...（合并冲突）...

// 切换到目标分支
git checkout master

// 执行merge操作（默认-ff）
git merge develop

```

合并`release`分支到`master`
> release上存在许多次commit记录，但我们希望release分支合并到master分支时，仅保留一个merge的commit记录
```JavaScript
// 切换到目标分支
git checkout master

// 执行merge --squash
git merge --squash release

```