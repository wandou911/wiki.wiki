### 清除工作区还没有add文件的修改

```
git checkout . #丢弃所有修改或删除，不影响新增或未跟踪的文件。会递归下级目录

git clean -nxdf #dry-run，先看下即将删除哪些文件，再执行下面的危险命令

git clean -df #删除所有未跟踪的文件和目录（不包含.gitignore的文件），危险命令

git clean -xdf #删除所有未跟踪的文件和目录（同时包含.gitignore的文件），危险命令

```

### 查看分支

```
git branch -a #查看所有分支

git branch -r #查看远程分支

git fetch origin dev5.5 #拉取远程分支dev5.5

git checkout -b dev(本地分支名称) origin/dev(远程分支名称)#在本地创建分支dev并切换到该分支
```

### 删除分支

```
git branch -d [branchname] #删除本地已合并的分支

git push origin --delete [branchname] #删除远程分支
```


### 分支-本地库-远程库代码的统一

```
    1. git checkout dev3.1 
    2. git fetch upstream                           
    3. git rebase upstream/dev3.1    (rebase不成功的话，先暂存修改的代码，再次rebase) 
    4. git push origin dev3.1 (将下载下来远程仓储的代码提交的自己的远程库)
    5. git add .                                     
    6. git commit -m “修复了XXX”             
    7. git push origin dev3.1             
    8. pull request                                   
    9. git fetch upstream                         
   10. git rebase upstream/dev3.1       
   11. git push origin dev3.1
```
