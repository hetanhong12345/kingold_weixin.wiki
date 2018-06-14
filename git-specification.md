## git 常用操作命令
* 创建新仓库   

```bash
git init
```
* 检出仓库   
```bash
git clone ssh://hetanhong@op.ipalfish.com:29418/palfish_front
```
* 添加与提交   

```bash
# 添加单个文件
git add filename

# 添加多个文件
git add file1 file2
# 添加所有vue文件
git add *.vue
# 添加文件夹
git add folder/


# 添加全部
git add .  
git add -A
# 提交到本地仓库 
git commit -m "commit text info"

```
* 删除文件

```bash 

# 从git库中删除文件
git rm file 
git rm file  -f

# 从git的索引库中移除

git rm --cache file

```
* 暂存修改   
  
```bash
# 暂存
git stash
# 恢复暂存
git stash pop
# 查看暂存列表
git stash list
# 清除暂存
git stash clear
```
* 拉取/合并   

```bash
# 拉取代码
git pull
# 拉取某一分支
git pull origin <branch_name>
# 同步本地仓库
git fetch
# 同步某一分支
git fetch origin <branch_name>

# 合并远程分支
git merge origin/<branch_name> --no-commit
git commit -m "merge origin into branch"
# 合并本地分支
 git merge <branch_name> --no-commit
 git commit -m "merge branchA into branch"
```
* 切换/新建分支   
```bash
# 切换分支
git checkout <branch_name>

# 新建分支
git checkout -b <branch_name>
```
* 删除分支   

```bash
# 删除
git branch -d <branch_name>
# 强制删除
git branch -D <branch_name>

# 删除远程分支 
git push origin --delete <branch_name>

或者
git branch -d <branch_name>;
git push origin :<branch_name>
```
* 查看提交历史   

```bash

git log

```
* 回退到某次提交

```bash

git reset --hard <commit_version>

```

### 提交代码流程
* 添加修改文件   
```bash
git add file
或者
git add .
```
* 添加提交信息   
```bash
git commit -m 'commit info'
```
* 拉取远程分支 
  
```bash
git fetch origin <branch_name>
# 或者
git fetch

```
* 如果远程分支有更新，则合并更新,并提交合并信息   

```bash
git merge origin/<branch_name> --no-commit
git commit -m 'megre origin branch'

```
* 如果合并产生了冲突，则解决冲突。
* 解决完冲突后，提交合并信息.   
```bash
git add .
git commit -m 'merge conflict'
```
* 将合并结果推送到远程分支   
```bash

git push origin <branch_name>

```
**拉取，合并，提交一定要指定分支**

[更多git 操作](https://git-scm.com/book/zh/v1)
