## git 常用操作命令
* 创建新仓库   

```bash
git init
```
* 检出仓库   
```bash
git clone git@10.10.10.6:kingold_app/kingold_vue.git
```
* 添加与提交   

```bash
# 添加文件
git add filename

# 添加多个文件
git add file1 file2
# 添加文件夹
git add folder/
# 添加全部
git add .
# 提交到本地仓库 
git commit -m "commit text info"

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
git pull origin branch
# 同步本地仓库
git fetch
# 同步某一分支
git fetch origin branch

# 合并远程分支
git merge origin/branch -m "merge origin into branch"
# 合并本地分支
 git merge branchA -m "merge branchA into branch"
```
* 切换分支   
```bash
git checkout branch
```


