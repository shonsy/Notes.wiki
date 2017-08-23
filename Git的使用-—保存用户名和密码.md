通过上两篇我们对Git应该都有了基本的了解了。但是有一个问题对于生性懒惰的程序员（安静说的是我）来说是非常枯燥无味的。那就是每次的提交都要输入密码，每次都要干重复的事情，这对于程序员来说是最不喜欢干的事情了——重复。所以这次就先把这个问题解决了再说。懒惰造就了程序员喜欢去解决问题。好了，言归正传。
   一、创建保存密码的文件
           1、在home文件夹，一般是 C:\Documents and Settings\Administrator 下建立文件 .git-credentials（不要带文件 
                 后缀名，windows下不允许直接创建以.开头的文件， 所以有一个小技巧：先创建一个文件名叫 ）git-
                 credentials 然后进入 git bash 使用命令：mv git-credentials .git-credentials将文件重命名成 .git-credentials
            2、用记事本打开这文件输入：https://{username}:{password}@github.com，保存
                 如：https://zhangsan:123456@github.com
     二、添加config项
                  1、进入 git bash然后输入：git config --global credential.helper store，执行完后去查看 C:\Documents and 
                 Settings\Administrator\.gitconfig 这个文件，发现多了一项：[credential] helper = store，就成功了。
       三、然后要重开 git bash 窗口，再提交就不用输入用户名密码
              注：第一次提交时还是需要输入 密码的，输入一次后就不用输入了