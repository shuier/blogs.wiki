wait
学习参考资料
* [jquery 源码分析](http://www.cnblogs.com/aaronjs/p/3279314.html)
* [jquery 中文文档](http://www.jquery123.com/api/)
* [jquery 学习中心](http://learn.jquery.com/),官方提供的非常棒的学习方式,学习中心不仅提供了jquery如何使用而且介绍了使用过程中要注意的地方，特别是jquery对象和原生的DOM对象之间在使用上的区别
   - 已在自己的开发目录中建立tryjquery项目，是使用jquery的项目
   - default action of the event, 超链接，表单提交
   - on off event listener, why?内存泄漏吗？
   - 事件分类，用户事件、浏览器事件等等，具体可以参考Mozilla Developer Network has a good reference of [available DOM events](https://developer.mozilla.org/en-US/docs/Web/Events).
   - 事件代理方法的背后是事件冒泡机制，如果注册太多事件会影响到性能和内存管理，why?可以深入研究一下
   - Ajax does not work across domains.For instance, a webpage loaded from example1.com is unable to make an Ajax request to example2.com as it would violate the same origin policy.As a work around, JSONP (JSON with Padding) uses <script> tags to load files containing arbitrary JavaScript content and JSON, from another domain. More recently browsers have implemented a technology called Cross-Origin Resource Sharing (CORS), that allows Ajax requests to different domains.