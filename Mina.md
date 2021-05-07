# Mina

Apache MINA是一个网络应用程序框架，可以帮助用户轻松开发高性能和高可伸缩性的网络应用程序。它通过Java NIO通过各种传输（例如TCP / IP和UDP / IP）提供了一个抽象的事件驱动的异步API。

Mina 可以轻松开发服务器。

![基于Mina 的应用程序的体系结构](https://mina.apache.org/assets/img/mina/apparch_small.png)



![Mina 组件](https://mina.apache.org/assets/img/mina/mina_app_arch.png)

基于Mina 的应用程序分为3层：

* I/O 服务——执行实际的I/O 操作
* I/O 过滤器链——将字节过滤或转换为指定的数据结构，以及将指定的数据结构转换为字节
* I/O 处理程序——实现业务逻辑



Mina 的底层依赖的主要为Java NIO 库，上层提供的是基于事件的异步接口。

异步发送数据：

* 发送操作首先会逆向穿过IoFilterChain，到达IoService。
* IoService 将本次调用封装成一个WriteRequest，放入Session 的WriteRequestQueue 中。
* 最后由IoProcessor 线程统一调度，flush 发送出去。
* 发送操作不会引起上层调用线程的阻塞。



Mina 服务器体系结构：

* 服务器在端口上侦听传入的请求，对其进行处理并发送答复。它还会为每个客户端创建并处理一个会话（只要我们有基于TCP或UDP的协议）。
* IoAcceptor在网络上侦听传入的连接/数据包。
* 对于新连接，将创建一个新会话，并在该会话中处理来自IP地址/端口组合的所有后续请求。
* 会话收到的所有数据包都按照图中的指定经过过滤器链。过滤器可用于修改数据包的内容（例如转换为对象，添加/删除信息等）。对于从原始字节到高级对象的转换，PacketEncoder / Decoder特别有用。
* 最后，数据包或转换后的对象落入IoHandler。IoHandler可用于满足业务需求。



服务端流程：

* 通过SocketAcceptor 同客户端建立连接。
* 连接建立后将I/O 交给I/O Processor 线程（I/O Processor 是多线程）。
* 通过IoProcessor 读取的数据经过IoFilterChain 中所有配置的IoFilter，进行消息过滤、格式转换等操作。IoFilter 将数据交给IoHandler 进行业务处理，完成整个读取过程。
* 通过IoSession 写出数据，交给IoHandler 进行业务处理。处理完成后交给IoFilterChain，进行消息过滤、格式转换等操作。最后通过IoProcessor 将数据写出到Socket 通道。



## IoService

* IoService 提供基本的I/O 服务，处理与应用程序以及与远端的所有交互，发送和接收消息，管理会话，连接等。
* IoAcceptor 为IoService 的服务端实现类，IoConnector 为IoService 的客户端实现类。
* IoService 的意义在于隐藏底层I/O 的细节，对上提供统一的基于事件的异步I/O 接口。每当有数据到达时，IoService 会先调用底层I/O 接口读取数据，封装成IoBuffer，并以事件的形式通知上层代码，从而将Java NIO 的同步I/O 接口转换成异步I/O。

![IoService 思维导图](https://mina.apache.org/assets/img/mina/IoService_mindmap.png)



## IoProcessor

* 在另一个线程上，负责检查是否有数据在通道上读写。
* 负责调用注册在IoService 上的过滤器，并在过滤器链之后调用IoHandler。



## IoFilter

* 定义一组拦截器（过滤器），实现包括日志输出、黑名单过滤、数据编/解码等功能。



## IoHandler

* 负责编写业务逻辑，收发数据。
* 每个IoService 都需要指定一个IoHandler。
* sessionCreated()，在I/O 处理器线程中调用，不要在其中进行耗时操作。
  * 对于TCP，表示连接接受。
  * 对于UDP，在收到UDP 数据时生成。
* sessionOpened()，默认在I/O 处理器线程中调用。如果配置了线程模型，则在I/O 处理器线程以外的线程中调用。
* sessionClosed()，会话已关闭，可以在其中清理资源。
* sessionIdle()，会话空闲，UDP 传输不会调用此函数。
* exceptionCaught()，在用户代码或Mina 引发异常时调用。如果是IOException，则关闭连接。
* messageReceived()，收到远端消息。
* messageSent()，消息发送后调用。



## IoSession

* 对底层连接的封装，一个IoSession 对应一个底层的I/O 连接（在Mina 中UDP 也被抽象成了连接）。
* 可以通过Session.getConfig() 获取IoSessionConfig 对象，对Session 进行配置。
* 通过IoSession，可以获取当前连接相关的上下文信息，并向远端发送数据。
* Session 关闭后会被移除，所以IoSession.closed() 返回的结果不可靠。



## IoBuffer

* 提供getString()/putString()、getAsciiInt()/putAsciiInt() 等。
* 具有可扩展的缓冲区，可以写入变长数据（该特性将在Mina 3 中发生变化）。
* 不指定类型时，默认使用堆缓冲区，性能更好。
* Mina 会在IoBuffer 被写出后，释放缓冲区，无需手动操作。

```java
int length = ...;
IoBuffer buffer = IoBuffer.allocate(length);
buffer.setAutoExpand(true);
buffer.put(指定长度字节数据);
buffer.put(更多数据);
```



## ProtocolCodecFilter

* 将协议逻辑与业务逻辑分开处理
* 将字节流转换为消息对象
  * 使用固定长度的消息
  * 使用固定长度的包头来指示包体的长度
  * 使用定界符（文本消息末尾的换行符）
* Mina 要求对于每个新会话都提供编/解码器，由于编/解码器一般不存储任何对话状态，因此可以让所有会话共享编/解码器实例（单例）。



## 使用Mina 实现Socket 通信

### 添加依赖

pom.xml

```xml
<project>
    <dependencies>
        <!--Mina-->
        <dependency>
            <groupId>org.apache.mina</groupId>
            <artifactId>mina-core</artifactId>
            <version>2.1.3</version>
        </dependency>
    </dependencies>
</project>
```



### 编解码器工厂

ByteArrayCodecFactory.java

```java
public class ByteArrayCodecFactory implements ProtocolCodecFactory {
    
    private ProtocolEncoder encoder;
    private ProtocolDecoder decoder;
    
    public ByteArrayCodecFactory() {
        encoder = new ByteArrayEncoder();
        decoder = new ByteArrayDecoder();
    }
    
    @Override
    public ProtocolEncoder getEncoder(IoSession ioSession) {
        return encoder;
    }
    
    @Override
    public ProtocolDecoder getDecoder(IoSession ioSession) {
        return decoder;
    }
}
```



### 编码器

ByteArrayEncoder.java

```java
public class ByteArrayEncoder extends ProtocolEncoderAdapter {
    
    @Override
    public void encode(IoSession ioSession, Object o, ProtocolEncoderOutput output) {
        if (o == null) {
            return;
        }
        
        byte[] data = (byte[]) o;// 格式为IoSession.write() 写出的数据格式
        if (data.length == 0) {
            return;
        }
        
        // 将数据放入IoBuffer，通过ProtocolEncoderOutput 发送到指定远程服务器
        IoBuffer buffer = IoBuffer.allocate(data.length);
        buffer.setAutoExpand(true);
        buffer.put(data);
        buffer.flip();
        output.write(buffer);
    }
}
```



### 解码器

ByteArrayDecoder.java

```java
public class ByteArrayDecoder extends ProtocolDecoderAdapter {
    
    @Override
    public boolean decode(IoSession ioSession, IoBuffer ioBuffer, ProtocolDecoderOutput output) throws Exception {
        // 通过IoBuffer.remaining() 获取可读数据的长度，如果可读长度未达到协议定义的消息长度（断包），返回false，等待下一次数据到来。
        // 如果协议的消息长度是可变长度，通过IoSession.mark()标记当前position，然后进行读取解析。如果解析数据不完整，可以再通过IoSession.reset()恢复position，返回false，等待下一次数据到来。
        int length = ...;
        byte[] data = new byte[length];
        ioBuffer.get(data);
        
        // 可以对数据进行其他校验
        
        output.write(data);// 将数据发送到IoHandler的messageReceived()中或者释放ReadFuture的同步方法awaitUninterruptibly()。
        // 如果还有未读数据（粘包），返回true，会再次调用当前方法，对未读数据进行解码。
        return ioBuffer.remaining() > 0;
    }
}
```



### Socket 服务端

* 创建用于监听传入连接的对象
  * NioSocketAcceptor 为监听传入TCP 连接的对象
  * NioDatagramAcceptor 为监听传入UDP 连接的对象
* 添加过滤器（日志过滤器、编解码过滤器等）
* 定义并设置处理程序（实现IoHandler），处理来自客户端的所有传入请求
* 绑定到指定端口并开始处理远程客户端



SocketServer.java

```java
public class SocketServer extends IoHandlerAdapter {
    
    private final int PORT = ...;
    
    private NioSocketAcceptor acceptor;
    
    public SocketServer() {
        try {
            acceptor = new NioSocketAcceptor();
            acceptor.getFilterChain().addLast("logger", new LoggingFilter());
            acceptor.getFilterChain().addLast("codec", new ProtocolCodecFilter(new ByteArrayCodecFactory()));// 设置自定义编解码器工厂（在工厂类中设置自定义编解码器）
            acceptor.getSessionConfig().setReuseAddress(true);// 复用地址，解决未正常停止服务器时再次连接报地址已占用问题。
            acceptor.setHandler(this);
            acceptor.bind(new InetSocketAddress(PORT));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    
    public void destroy() {
        if (acceptor != null) {
            acceptor.unbind();
            acceptor.dispose();
            acceptor = null;
        }
    }
    
    @Override
    public void sessionOpened(IoSession session) {
        // 有新的客户端连接
    }
    
    @Override
    public void sessionClosed(IoSession session) {
        // 客户端断开连接
    }
    
    @Override
    public void messageReceived(IoSession session, Object message) {
        // 接收到客户端发来的数据（已经过编码器转换）
        byte[] data = (byte[]) message;
    }
    
    @Override
    public void exceptionCaught(Iosession session, Throwable cause) {
        cause.printStackTrace();
        // 与客户端的连接发生异常，主动断开连接。
        session.closeNow();
    }
}
```



### Socket 客户端

* 创建连接器，设置连接属性（可自定义编解码器工厂）
  * NioSocketConnector 为TCP 连接器实现类
  * NioDatagramConnector 为UDP 连接器实现类
* 建立连接（支持多路连接，需要自行管理每个连接的IoSession 对象）
* 同步发送数据
* 同步/异步接收数据
* 断开连接（当前连接器可再次发起连接，且不限连接地址）
* 释放连接器资源



#### 同步Socket 客户端

SocketClient.java

```java
public class SocketClient {
    
    private IoConnector connector;
    private IoSession ioSession;
    
    private final long CONNECT_TIMEOUT_MILLIS = 500;// 连接超时时间
    private final long WRITE_TIMEOUT_MILLIS = 500;// 发送数据超时时间
    private final long READ_TIMEOUT_MILLIS = 500;// 读取数据超时时间
    
    public SocketClient() {
        initConnector();
    }
       
    public void destroy() {
        if (connector == null) {
            return;
        }
        disposeConnector();
    }
    
    private void initConnector() {
        connector = new NioSocketConnector();
        connector.setConnectTimeoutMillis(CONNECT_TIMEOUT_MILLIS)；// 设置连接超时时间
        connector.getFilterChain().addLast("logger", new LoggingFilter());// 添加日志过滤器
        connector.getFilterChain().addLast("codec", new ProtocolCodecFilter(new ByteArrayCodecFactory()));// 设置自定义编解码器工厂（在工厂类中设置自定义编解码器）
        connector.getSessionConfig().setUseReadOperation();// 设置同步接收数据
    }
    
    private void disposeConnector() {
        if (connector != null) {
            connector.dispose();
            connector = null;
        }
    }
    
    public boolean connect(String ip, int port) throws Exception {
        if (connector == null) {
            throw new Exception("客户端已销毁，无法建立连接。");
        }
        
        // 支持多路连接，此处不做限制。
        
        // 参数校验
        if (StringUtils.isEmpty(ip) || port <= 0) {
            return false;
        }
        
        try {
            ConnectFuture future = connector.connect(new InetSocketAddress(ip, port));// 向指定IP、端口的远程主机发起连接请求
            future.awaitUninterruptibly();// 同步等待连接建立，连接超时将会在获取会话对象时抛出异常。
            if (!future.isConnected()) {
                return false;
            }
            ioSession = future.getSession();// 连接建立后返回会话对象IoSession，通过IoSession 跟服务端进行数据交互。
        } catch (Exception e) {
            e.printStackTrace();
            return false;
        }
        
        return true;
    }
    
    public void disconnect() throws Exception {
        if (connector == null) {
            throw new Exception("客户端已销毁，无法断开连接。");
        }
        
        if (ioSession != null) {
            ioSession.closeNow();
            ioSession = null;
        }
    }
    
    public boolean write(byte[] data) throws Exception {
        if (connector == null) {
            throw new Exception("客户端已销毁，无法发送数据。");
        }
        
        if (ioSession == null || !ioSession.isConnected()) {
            throw new Exception("无效的Socket会话，无法发送数据。");
        }
        
        // 校验参数
        if (data == null || data.length == 0) {
            return false;
        }
        
        WriteFuture future = ioSession.write(data);// 直接写出数据，由编码器进行编码，放入IoBuffer 发送。
        return future.awaitUninterruptibly(WRITE_TIMEOUT_MILLIS, TimeUnit.MILLISECONDS);// 同步等待发送数据结果，发送数据超时将会返回false。
    }
    
    public byte[] read() throws Exception {
        if (connector == null) {
            throw new Exception("客户端已销毁，无法读取数据。");
        }
        
        if (ioSession == null || !ioSession.isConnected()) {
            throw new Exception("无效的Socket会话，无法读取数据。");
        }
        
        try {
            ReadFuture future = ioSession.read();
            boolean result = future.awaitUninterruptibly(READ_TIMEOUT_MILLIS, TimeUnit.MILLISECONDS);// // 同步等待读取数据结果，读取数据超时将会返回false。
            if (result) {
                return (byte[]) future.getMessage();// 已经过解码器解码，从IoBuffer 中读取数据后返回。
            }
            return null;
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
}
```



#### 异步Socket 客户端

SocketClient.java

```java
public class SocketClient extends IoHandlerAdapter {
    
    private IoConnector connector;
    private IoSession ioSession;
    
    private final long CONNECT_TIMEOUT_MILLIS = 500;// 连接超时时间
    private final long WRITE_TIMEOUT_MILLIS = 500;// 发送数据超时时间
    
    public SocketClient() {
        initConnector();
    }
       
    public void destroy() {
        if (connector == null) {
            return;
        }
        disposeConnector();
    }
    
    private void initConnector() {
        connector = new NioSocketConnector();
        connector.setConnectTimeoutMillis(CONNECT_TIMEOUT_MILLIS)；// 设置连接超时时间
        connector.getFilterChain().addLast("logger", new LoggingFilter());// 添加日志过滤器
        connector.getFilterChain().addLast("codec", new ByteArrayCodecFactory());// 设置自定义编解码器工厂（在工厂类中设置自定义编解码器）
        connector.setHandler(this);// 设置处理器，异步接收数据。
    }
    
    private void disposeConnector() {
        if (connector != null) {
            connector.dispose();
            connector = null;
        }
    }
    
    public boolean connect(String ip, int port) throws Exception {
        if (connector == null) {
            throw new Exception("客户端已销毁，无法建立连接。");
        }
        
        // 支持多路连接，此处不做限制。
        
        // 参数校验
        if (StringUtils.isEmpty(ip) || port <= 0) {
            return false;
        }
        
        try {
            ConnectFuture future = connector.connect(new InetSocketAddress(ip, port));// 向指定IP、端口的远程主机发起连接请求
            future.awaitUninterruptibly();// 同步等待连接建立，连接超时将会在获取会话对象时抛出异常。
            if (!future.isConnected()) {
                return false;
            }
            ioSession = future.getSession();// 连接建立后返回会话对象IoSession，通过IoSession 跟服务端进行数据交互。
        } catch (Exception e) {
            e.printStackTrace();
            return false;
        }
        
        return true;
    }
    
    public void disconnect() throws Exception {
        if (connector == null) {
            throw new Exception("客户端已销毁，无法断开连接。");
        }
        
        if (ioSession != null) {
            ioSession.closeNow();
            ioSession = null;
        }
    }
    
    public boolean write(byte[] data) throws Exception {
        if (connector == null) {
            throw new Exception("客户端已销毁，无法发送数据。");
        }
        
        if (ioSession == null || !ioSession.isConnected()) {
            throw new Exception("无效的Socket会话，无法发送数据。");
        }
        
        // 校验参数
        if (data == null || data.length == 0) {
            return false;
        }
        
        WriteFuture future = ioSession.write(data);// 直接写出数据，由编码器进行编码，放入IoBuffer 发送。
        return future.awaitUninterruptibly(WRITE_TIMEOUT_MILLIS, TimeUnit.MILLISECONDS);// 同步等待发送数据结果，发送数据超时将会返回false。
    }
    
    @Override
    public void messageReceived(IoSession session, Object message) {
        byte[] data = (byte[]) message;// 已经过解码器解码，从IoBuffer 中读取数据后返回。
    }
    
    @Override
    public void exceptionCaught(IoSession session, Throwable cause) {
        cause.printStackTrace();
        
        // 连接、通讯发生异常时，主动断开连接（可以先发送业务错误码）。
        try {
            disconnect();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```



## 通过CumulativeProtocolDecoder 处理断包粘包问题

CumulativeProtocolDecoder

* 累积性协议解码器
* 用于处理粘包、断包问题
* 还可以用于实现同步Socket 客户端短连接模式下多次读取数据的功能

doDecode()

* 返回true 时，如果未从内部IoBuffer 缓冲区读取数据，会抛出非法的状态异常。
* 返回true 时，如果已经从内部IoBuffer 缓冲区读取了数据，CumulativeProtocolDecoder 会检查缓冲区内是否还有未读数据。如果有，就继续调用doDecode()。否则就停止对doDecode()的调用，直到有新的数据被缓冲进来。
* 返回false 时，CumulativeProtocolDecoder 会停止对doDecode()的调用，并检查缓冲区内是否还有未读数据。如果有，就将含有剩余数据的IoBuffer 缓冲区保存到IoSession 中，等下一次数据到来时可以从IoSession 中提取合并。否则就清空IoBuffer 缓冲区。



ByteArrayDecoder.java

```java
public class ByteArrayDecoder extends CumulativeProtocolDecoder {
    
    @Override
    public boolean decode(IoSession ioSession, IoBuffer ioBuffer, ProtocolDecoderOutput output) throws Exception {
        // 通过IoBuffer.remaining() 获取可读数据的长度，如果可读长度未达到协议定义的消息长度（断包），返回false，等待下一次数据到来。
        // 如果协议的消息长度是可变长度，通过IoSession.mark()标记当前position，然后进行读取解析。如果解析数据不完整，可以再通过IoSession.reset()恢复position，返回false，等待下一次数据到来。
        int length = ...;
        byte[] data = new byte[length];
        ioBuffer.get(data);
        
        // 可以对数据进行其他校验
        
        output.write(data);// 将数据发送到IoHandler的messageReceived()中或者释放ReadFuture的同步方法awaitUninterruptibly()。
        // 如果还有未读数据（粘包），返回true，会再次调用当前方法，对未读数据进行解码。
        return ioBuffer.remaining() > 0;
    }
}
```



## 日志过滤器



## 状态机

### 添加依赖

pom.xml

```xml
<project>
    <dependencies>
        <!--Mina 状态机-->
        <!-- https://mvnrepository.com/artifact/org.apache.mina/mina-statemachine -->
        <dependency>
            <groupId>org.apache.mina</groupId>
            <artifactId>mina-statemachine</artifactId>
            <version>2.1.3</version>
        </dependency>
    </dependencies>
</project>
```

todo



## 在Spring 中集成Mina

todo