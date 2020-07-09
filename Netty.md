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

* 在处理UDP 时，Netty 将UDP 无连接的特性暴露出来；Mina 对UDP 进行了高层次的抽象，将UDP 当成“面向连接”的协议。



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

`注：无法加载时，需替换Maven 国内镜像。`



### 服务端处理器

* 继承`ChannelInboundHandlerAdapter`或`ChannelInboundHandler`。
* 在`channelRead()`中处理客户端发来的消息（类型为ByteBuf）并在处理完毕后释放资源。
* 在`exceptionCaught()`中处理异常，通常在netty 发生I/O 错误，或Handler 处理事件时抛出异常时回调。可以在其中记录异常日志，给客户端返回包含错误信息的响应消息，并关闭连接。

```java
public class NettyServerHandler extends ChannelInboundHandlerAdapter {
    
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        try {
            // 处理消息
        } finally {
            ReferenceCountUtil.release(msg);
        }
    }
    
    @Override
    public void exceptionCaught(ChannelhandlerContext ctx, Throwable cause) {
        cause.printStackTrace();
        // 常规业务中，发生异常时需要返回一个异常码给客户端后，再关闭连接。
        ctx.close();
    }
}
```



### 服务端

* 使用ServerBootstrap 协助类来搭建服务端。
* 在ServerBootstrap 中配置一个boss 线程组，负责接收客户端的连接，并将其注册到worker 线程组。
* 在ServerBootstrap 中配置一个worker 线程组，处理数据通信。
* 在ServerBootstrap 中指定NioServerSocketChannel 类，用于初始化新的Channel 去接收到达的客户端连接。
* 在ServerBootstrap 中配置handler，用于处理新接收的Channel，并在Channel 的ChannelPipeline 中添加不同的handler 实现服务端应用逻辑（如：入站处理器、编码器、解码器等）。
* 在ServerBootstrap 中对Channel 进行参数配置（如：服务端可连接队列数量、通道是否保持长连接等）。
* 通过ServerBootstrap 绑定端口并启动服务器，当前操作为异步处理并返回一个ChannelFuture，同步操作需调用ChannelFuture 类的`sync()`。
* 通过ChannelFuture 停止服务器，并停止boss 和worker 线程组。

```java
public class NettyServer {
    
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



### 客户端处理器

* 继承`ChannelInboundHandlerAdapter`或`ChannelInboundHandler`。
* 在`channelRead()`中处理客户端发来的消息（类型为ByteBuf）并在处理完毕后释放资源。短连接模式客户端可以在读取完消息内容后调用`ChannelHandlerContext.close()`主动关闭连接。
* 在`exceptionCaught()`中处理异常，通常在netty 发生I/O 错误，或Handler 处理事件时抛出异常时回调。可以在其中记录异常日志，给客户端返回包含错误信息的响应消息，并关闭连接。

```java
public class NettyClientHandler extends ChannelInboundHandlerAdapter {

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



### 客户端

* 使用Bootstrap 协助类来搭建客户端。
* 在Bootstrap 中配置一个线程组，同时作为boss 线程组和worker 线程组，处理数据通信。
* 在Bootstrap 中指定NioSocketChannel 类，用于创建客户端Channel。
* 在Bootstrap 中配置handler，用于处理新创建的Channel，并在Channel 的ChannelPipeline 中添加不同的handler 实现客户端应用逻辑（如：入站处理器、编码器、解码器等）。
* 在Bootstrap 中对Channel 进行参数配置（如：通道是否保持长连接等）。
* 通过Bootstrap 连接服务器，当前操作为异步处理并返回一个ChannelFuture，同步操作需调用ChannelFuture 类的`sync()`。
* 通过ChannelFuture 关闭与服务器的连接，并停止线程组。

```java
public class NettyClient {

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
                                    .addLast(new NettyClientHandler());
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



## Channel 生命周期

### 通过ChannelInboundHandlerAdapter 管理Channel 的生命周期

* channelActive()，当连接建立后回调。
* channelInactive()，当连接断开后回调。
* channelRead()，当接收到客户端发来的消息时回调。
* exceptionCaugth()，在netty 发生I/O 错误，或Handler 处理事件时抛出异常时回调。



## ChannelHandlerContext

* ChannelHandlerContext 能触发多种I/O 事件和操作，通过调用`write()`将数据写入缓存，再调用`flush()`将数据刷新到网络中，也可以直接调用`writeAndFlush()`同时完成写入缓存及推送操作。回声服务器在调用`write(Object)` 将数据返回时，netty 已经释放了消息所占用的资源，不需要再手动释放。

* ChannelHandlerContext.write() 和writeAndFlush() 方法返回ChannelFuture。ChannelFuture表示尚未发生的I/O 操作。这意味着，由于Netty中的所有操作都是异步的，因此可能尚未执行任何请求的操作。立即调用ChannelFuture.close() 方法关闭ChannelFuture 可能导致请求的操作不执行。可以向ChannelFuture 注册监听器，在I/O 操作完成后执行关闭操作（netty 提供的`ChannelFutureListener.CLOSE`监听器实现了该操作）。

* 可以通过`ChannelHandlerContext.alloc()`获取ByteBufAllocator（字节缓冲区分配器），用`ByteBufAllocator.buffer(int)`来分配一个新的缓冲区。

  

## Netty 服务端群发消息

```java
public class NettyServerHandler extends ChannelInboundHandlerAdapter {
    
    private ChannelGroup channels = new DefaultChannelGroup(GlobalEventExecutor.INSTANCE);
    
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        channels.add(ctx.channel());
        try {
            // 处理消息
        } finally {
            ReferenceCountUtil.release(msg);
        }
    }
    
    @Override
    public void channelInactive(ChannelHandlerContext ctx) {
        channels.remove(ctx.channel());
    }
    
    @Override
    public void exceptionCaught(ChannelhandlerContext ctx, Throwable cause) {
        cause.printStackTrace();
        // 常规业务中，发生异常时需要返回一个异常码给客户端后，再关闭连接。
        ctx.close();
    }
    
    /**
     * 群发消息
     * @param msg
     */
    public void writeToAllChannels(Object msg) {
        channels.writeAndFlush(msg);// 只能发送ByteBuf 类型数据。
    }
}
```



## Spring Boot 整合Netty



## API 工具类

### ByteBuf

* ByteBuf 有两个指针，分别用于读取\写入操作，不需要像java.nio.ByteBuffer 一样手动调用flip() 切换读写模式。

```java
/**
 * ByteBuf 工具类
 */
public class ByteBufUtils {

    private ByteBufUtils() {}

    private static final Charset CHARSET = CharsetUtil.UTF_8;

    /**
     * ByteBuf 转字符串
     * @param buffer
     * @return ByteBuf 为空或不可读时，返回null。
     */
    public static String byteBufToString(ByteBuf buffer) {
        if (buffer == null || !buffer.isReadable()) {
            return null;
        }
        return buffer.toString(CHARSET);
    }

    /**
     * 字符串转ByteBuf
     * @param msg
     * @return 字符串为空时，返回null。
     */
    public static ByteBuf stringToByteBuf(String msg) {
        if (msg == null) {
            return null;
        }
        return Unpooled.copiedBuffer(msg, CHARSET);
    }

    /**
     * ByteBuf 转Long
     * @param buffer
     * @return ByteBuf 为空或可读内容不足4个字节时，返回null。否则，将从ByteBuf 中读取4个字节的32位长整型数据并返回。
     */
    public static Long byteBufToLong(ByteBuf buffer) {
        if (buffer == null || buffer.readableBytes() < 4) {
            return null;
        }
        return buffer.readUnsignedInt();
    }
}
```

