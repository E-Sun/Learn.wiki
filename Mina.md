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
        connector.getFilterChain().addLast("codec", new ByteArrayCodecFactory());// 设置自定义编解码器工厂（在工厂类中设置自定义编解码器）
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