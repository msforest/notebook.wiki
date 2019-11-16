![http](./dist/node-http.png)

## Agent

管理客户端发送的请求连接实例，维护请求实例的队列，减少 socket 的创建

## request(返回的是 ClientRequest)

模拟浏览器发起请求，等同于 Ajax；http.get 是其中一种简化方式

## createServer(返回的是 Server)

创建服务器，监听端口

## ServerResponse

响应流，也叫输出流(Writable)

## IncomingMessage

请求流，也叫读取流(Readable)
