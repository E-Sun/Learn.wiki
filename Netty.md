# Netty

Netty 是由JBOSS 提供的一个开源的Java NIO 框架，Netty 提供异步的、事件驱动的网络应用程序框架和工具，用于快速开发可维护的高性能协议服务器和客户端程序。



## Netty VS Mina



### Netty 的优势

* Netty 解决了Mina 将内核和一些特性紧密联系导致性能下降的问题。
* Netty 的文档更加清晰，拥有Mina 的很多特性。
* Netty 的使用更简单，可以自定义处理upstream events/downstream events，可以使用decoder 和encoder 对内容编解码。
* Netty 更新周期短。
* Netty 支持Google protocal buf，有更完整的IoC容器支持（Spring、guice、jbossmc 和osgi）



### 不同

* 在处理UDP 时，Netty 将UDP 无连接的特性暴露出来；Mina 对UDP 进行了高层次的抽象，将UDP 当初“面向连接”的协议。



## Netty 简单实现

### 添加依赖

pom.xml

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-all</artifactId>
    <version>4.1.36.Final</version>
</dependency>
```



### 服务端处理器

```java
public class CustomNettyServerHandler extends ChannelInboundHandlerAdapter {
    
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        // 接收、处理消息
    }
    
    @Override
    public void exceptionCaught(ChannelhandlerContext ctx, Throwable cause) {
        // 接收处理消息发生异常时的异常处理机制
        // Close the connection when an exception is raised.
        cause.printStackTrace();
        // 常规业务中，发生异常时需要返回一个异常码给客户端后，再关闭连接。
        ctx.close();
    }
}
```



### 服务端逻辑处理类

```java
public class CustomNettyServer {
    
    private int port;
    
    public CustomNettyServer(int port) {
        this.port = port;
    }
    
    public void run() throws Exception {
        EventLoopGroup bossGroup = new NioEventLoopGroup();// boss 线程组用于处理连接工作，接收客户端的TCP连接。
        EventLoopGroup workerGroup = new NioEventLoopGroup();// work 线程组用于处理I/O相关的读写操作，或者执行系统Task、定时任务Task等。
        try {
            ServerBootstrap b = new ServerBootstrap();
            b.group(bossGroup, workerGroup)
                    .channel(NioServerSocketChannel.class)
                    .childHandler(new ChannelInitializer<SocketChannel>() {
                        @Override
                        public void initChannel(SocketChannel ch) {
                            ch.pipeline().addLast(new NettyServerHandler());
                        }
                    })// 添加接收消息的处理器
                    .option(ChannelOption.SO_BACKLOG, 1024)// 服务端可连接队列数，对应TCP/IP协议listen函数中backlog参数。
                    .childOption(ChannelOption.SO_KEEPALIVE, true);// 设置TCP长连接，一般如果两个小时内没有数据的通信时，TCP会自动发送一个活动探测数据报文。

            // Bind and start to accept incoming connections.
            ChannelFuture f = b.bind(port).sync();

            // Wait until the server socket is closed.
            // In this example, this does not happen, but you can do that to gracefully
            // shut down your server.
            f.channel().closeFuture().sync();
        } finally {
            workerGroup.shutdownGracefully();
            bossGroup.shutdownGracefully();
        }
    }
}
```



* ChannelHandlerContext.write() 和writeAndFlush() 方法返回ChannelFuture。ChannelFuture表示尚未发生的I / O操作。这意味着，由于Netty中的所有操作都是异步的，因此可能尚未执行任何请求的操作。立即调用ChannelFuture.close() 方法关闭ChannelFuture 可能导致请求的操作不执行。



### 客户端处理器

```java
public class CustomNettyClientHandler extends ChannelInboundHandlerAdapter {

    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        ByteBuf m = (ByteBuf) msg;
        try {
            String message = buf.toString(CharsetUtil.UTF_8);
            System.out.println(message);
            ctx.close();
        } finally {
            m.release();
        }
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) throws Exception {
        cause.printStackTrace();
        ctx.close();
    }
}
```



### 客户端逻辑处理类

```java
public class CustomNettyClient {

    private static String host = "127.0.0.1";
    private static int port = 9090;

    public static void main(String[] args) throws InterruptedException {
        EventLoopGroup workerGroup = new NioEventLoopGroup();

        try {
            Bootstrap b = new Bootstrap();
            b.group(workerGroup)
                    .channel(NioSocketChannel.class)
                    .option(ChannelOption.SO_KEEPALIVE, true)
                    .handler(new ChannelInitializer<SocketChannel>() {
                        @Override
                        protected void initChannel(SocketChannel socketChannel) throws Exception {
                            socketChannel.pipeline()
                                    .addLast(new CustomNettyClientHandler());
                        }
                    });

            // Start the client.
            ChannelFuture f = b.connect(host, port).sync();

            // Wait until the connection is closed.
            f.channel().closeFuture().sync();
        } finally {
            workerGroup.shutdownGracefully();
        }
    }
}
```



## Spring Boot 整合Netty



## API 工具类

### ByteBuf

* ByteBuf 有两个指针，分别用于读取\写入操作，不需要手动调用java.nio.ByteBuffer.flip() 进行翻转。



### Netty ByteBuf 与String 相互转换

```java
// ByteBuf 转String
ByteBuf buf = ...;
String message = buf.toString(CharsetUtil.UTF_8);

// String 转ByteBuf
String message = ...;
ByteBuf buf = Unpooled.wrappedBuffer(message.getBytes(CharsetUtil.UTF_8));

// String 转ByteBuf
String message = ...;
ByteBuf buf = Unpooled.copiedBuffer(message, CharsetUtil.UTF_8);
```

