
1. git是什么？为什么用它？

  git是一款免费的、开源的分布式版本控制系统。

  用它是因为
  * 自己本地代码多了之后要有效地进行管理，如如何回滚到上一版代码
  * 多个人合作时，如何对同一份代码进行有效管理
  * 它比集中的分布式版本控制系统之间的区别，比集中的安全

2. 因为听说过github，所以git与github之间的区别是什么

  git是版本控制系统，如同svn等

  github提供了git公共服务，相当于公共远程服务器的功能，同时它还提供了一个可访问的网站，里面有许多开源的git项目

3. git体系结构及常用语法
  * 了解git它的体系结构，才能明白它的工作原理
  * 了解了工作原理，再掌握一些常用语法
  * 参考文章：
    - [git使用简易指南](http://blog.it985.com/82.html)
    - [git远程操作详解](http://blog.it985.com/723.html)
    - [git官方教程](http://blog.it985.com/857.html)
    - [git使用心得](http://blog.it985.com/861.html)

4. git的帮助语法
  * 下面三种方法查看git的命令与使用
   <pre><code>
    $ git help
    $ git --help 
    $ man git-
   </code></pre>
  * 查看git命令的可用参数，需替换command为你想要的命令名
    <pre><code>$ git help command</code></pre>

5. 自己的使用心得