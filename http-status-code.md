<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [http 状态码](#http-%E7%8A%B6%E6%80%81%E7%A0%81)
  - [3 开头的状态码](#3-%E5%BC%80%E5%A4%B4%E7%9A%84%E7%8A%B6%E6%80%81%E7%A0%81)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# http 状态码

## 3 开头的状态码

301/302 是 http1.0 定义的，303/307 是 http1.1 定义的，本质上 302 已经被 303/307 取代了，为了向后兼容，故而留着

1. 301 永久重定向，浏览器可以缓存新的 url，在之后的请求中，直接请求新的 URL，而且能随意修改 http method
1. 302 临时重定向，浏览器不能缓存新的 URL，在之后的请求中，还是请求原始 URL，然后重新发起重定向，也能随意修改 http method
1. 303 和 302 类似，但第二次只允许 GET，将其他 method 转换为 GET
1. 307 和 302 类型，但第二次不允许改变 http method
1. 308 和 301 类似，但第二次不允许改变 http method

- [HTTP redirect codes for SEO explained](https://www.contentkingapp.com/academy/redirects/)
- [What is URL redirection?](https://www.logicbig.com/quick-info/web/url-redirection.html)
- [HTTP 中的 301、302、303、307、308 响应状态码](https://zhuanlan.zhihu.com/p/60669395)
