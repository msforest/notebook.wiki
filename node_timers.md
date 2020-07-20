<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Timeout(由 setTimeout 和 setInterval 返回)](#timeout%E7%94%B1-settimeout-%E5%92%8C-setinterval-%E8%BF%94%E5%9B%9E)
- [Immediate(node.js 独有，由 SetImmediate 返回)](#immediatenodejs-%E7%8B%AC%E6%9C%89%E7%94%B1-setimmediate-%E8%BF%94%E5%9B%9E)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

> 模拟与浏览器等同功能的定时器(setTimeout/setInterval)

**预习概念**

- [事件循环](Event-Loop)

**node vs browser**

1. setTimeout 函数里的 this 意义不同，浏览器指代全局变量 window，node 指代 Timeout 对象
2. timer 参数不接受字符串，若为字符串，则抛错；

## Timeout(由 setTimeout 和 setInterval 返回)

- hasRef
- ref
- refresh
- unref

## Immediate(node.js 独有，由 SetImmediate 返回)

- hasRef
- ref
- unref

对于 clearImmediate / clearTimeout / clearInterval 是可以混用的，都达到取消的功能
