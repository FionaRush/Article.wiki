## **分支切换**

 1. 确保在远程有自己的分支
 2. 把本地修改的内容保存到堆栈中
```
   git status  //查看本地修改状态 
   git add .  //添加到本地 
   git stash  pop  //把内容保存在堆栈中
```
3. 修改本地分支
```
	git fetch   //代码匹配 
	git checkout -b devYou
	origin/you远程分支   //根据远程分支，创建并切换分支 
```
4. 分支切换成功，把堆栈中的修改放出来
```
    git stash pop  //切换后放出本地存入的代码
```



## 提交代码
1. 先把自己的代码保存本地dev_feat分支
```
git status
git add .
git stash
```
2. 拉去远程dev_feat分支
```
git fetch origin
git rebase origin/dev_feat
```
3. 将自己的代码放到线上并且通知人员review
```
git stash pop
git add .
git commit -m '注释'
git push origin 
```

## 再次提交
原有的提交记录没有合并，继续追加fg
```git commit --amend```
```如果commit之后撤回```
```git reset --soft HEAD^```
当缺少changeId：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20200205171307356.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L21hamluZzA1MjA=,size_16,color_FFFFFF,t_70)
```
git commit --amend
```
## 合并自己代码到指定（test）分支
1，先把自己的本地开发分支切换为测试分支
```
git checkout test
git fetch origin
git rebase origin/test
```
2，把自己的远程的代码合并到test测试分支
使用参数--no-ff，避免快速合并
```
git merge dev --no-ff
```
3，把本地的test分支推到远程test分支
```
git push origin
```
