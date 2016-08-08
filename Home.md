

<markdown>
## 注册git账户    
1. 注册账户    
[git注册网址](https://github.com/)        
注册邮箱为公司邮箱    
![home](https://cloud.githubusercontent.com/assets/19727083/17468632/6d5baa4a-5d5c-11e6-9142-31767cb3bbc8.jpg)    

2. 账户NAME修改为中文真实名称    
![name](https://cloud.githubusercontent.com/assets/19727083/17468674/bec72526-5d5c-11e6-97b1-96d3d1e77ba0.jpg)

3. 将注册账户时设置的账户名发送组长

## 账户中建立代码分支    
### 建立master分支
1. 打开需要建立分支的服务器远程仓库页面    
2. 点击右上方的fork    
![001](https://cloud.githubusercontent.com/assets/19727083/17470246/67eade62-5d6d-11e6-9e6b-00b2baefa75c.jpg)
3. 弹出对话框中选择用户组     
![select](https://cloud.githubusercontent.com/assets/19727083/17470192/f10bcca2-5d6c-11e6-9500-bf34de03e355.jpg)   
   
### 创建dev分支    
fork服务器远程仓库后，我们的账户下就会有一个相同名称的仓库(本地远程仓库)，并且该仓库下有个默认分支master.     
我们需要对我们账户下的master分支再创建一个dev分支用于开发，master分支保持与源仓库同步.        

1. 进入到刚才创建好的本地远程仓库页面     
2. 打开branch，输入框中输入` dev ` 后点击`CreateBranch:dev`    
![004](https://cloud.githubusercontent.com/assets/19727083/17470487/5d5db7ba-5d6f-11e6-8f84-15b3cec3f6cb.jpg)

## 创建本地仓库    
账户中创建成功后，我们需要将仓库中代码拉取到本地，创建本地仓库.    
### clone本地远程仓库
在本地远程仓库页面找到` Clone or download ` 按钮，打开后拷贝仓库url    
![101](https://cloud.githubusercontent.com/assets/19727083/17470952/fc4a25b8-5d72-11e6-9311-133120586c07.jpg)    
 
资源管理器中进入到存放代码的文件目录，在鼠标右键菜单中找到` git bash here `    
在打开的命令行中输入 `git clone [拷贝的远程仓库url]` Clone远程仓库代码    
![102](https://cloud.githubusercontent.com/assets/19727083/17471112/4df83746-5d74-11e6-98b6-225195e7a07d.jpg)    

### 本地创建dev分支    
远程仓库Clone成功后,进入到本地新建的仓库目录下打开git命令行（git brash here）.    
git 命令行中输入 `git branch dev ` 本地创建dev分支     
![103](https://cloud.githubusercontent.com/assets/19727083/17471305/cf56eb9c-5d75-11e6-96d8-cac72f871e37.jpg)

`git branch -v ` 查看本地分支    
`git branch -d  [分支名]` 删除本地分支    

### 本地创建服务器远程仓库链接
本地新建的仓库目录下打开git命令行（git brash here）.    
git 命令行中输入 `git remote add upstream [服务器远程仓库url] ` 本地创建远程服务器链接    
![104](https://cloud.githubusercontent.com/assets/19727083/17471423/8a497c12-5d76-11e6-94be-4f94432fb6aa.jpg)    

`git remote --v ` 查看本地链接      
`git remote rm upstream` 删除远程服务器链接    

## Git插件设置
安装
 
## 代码管理    
### 提交代码    
代码提交操作一般遵循以下步骤：
#### Commit本地dev分支的改动    
* Virsual Studio 中提交    

1. 进入团队资源管理器     
2. 点击更改    
3. 分支选择dev    
4. 输入提交信息    
5. 选择并点击**全部提交**

![201](https://cloud.githubusercontent.com/assets/19727083/17473457/2d88d434-5d83-11e6-9ce3-11b6143dac69.jpg)    
![202](https://cloud.githubusercontent.com/assets/19727083/17473472/3d325568-5d83-11e6-8fb6-b0cc7c360a6a.jpg)    
#### 同步master分支    
```
git checkout master
git pull upstream master
git push origin master
``` 
#### merge本地分支    
```
git checkout dev
git merge master
```    
#### 处理合并冲突（如果有）
#### push本地dev分支  
```  
git push origin dev
```
</markdown>