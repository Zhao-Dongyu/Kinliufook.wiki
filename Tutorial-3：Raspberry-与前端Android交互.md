![pin](https://github.com/WolffyAndy/Kinliufook/blob/master/img/qianduan.png)

上图为开关门系统的实现图，有两个按钮实现门的关闭和开启，按钮上面的区域显示实时的视频。


# Android Socket通信原理： 

1、中间的管道连接是通过InputStream/OutputStream流实现的 

2、一旦管理建立起来可以进行通信 

3、关闭管道的同时意味着关闭Socket 

4、当对同一个Socket创建重复管道时会异常 

5、通信过程中顺序很重要：服务器端首先得到输入流，然后将输入流信息输出到其各个 客户端；客户端先建立连接后先写入输出流，然后再获得输入流，不然会有EOFException的异常。

# Android客户端代码，主要包括两个部分。

## 1、layout文件夹下的XML布局文件实现安卓客户端的界面设计，主要使用了两种控件，webview和button。

WebView是android中一个非常重要的控件，它的作用是用来展示一个web页，可用来实现视频播放的功能。

使用WebView之前，不要忘记在清单文件中声明访问网络权限。

Button用来实现开关门的交互。

## 2，MainActivity.java用来实现功能交互交互。

### （1）WebView实现：findViewByID方法获取到WebView的实例，然后调用WebView的getSettings（）方法可以设置一些浏览属性，这里只是调用了setJavaScriptEnable（）方法来让WebView支持JavaScript脚本。

接下来调用WebView的setWebViewClient()方法，并传入了一个WebViewClient实例。然后调用WebView的loadURL方法将网址传入。

### （2）树莓派与android客户端之间的通信我采用socket来实现。

#### 1)、创建Socket的方法 

    Socket(InetAddress remoteAddress, int remotePort); 

利用Socket的构造函数，可以创建一个TCP套接字后，先连接到指定的远程地址和端口号 

#### 2)、操作Socket的方法 

    InputStream getInputStream(); 
    OutputStream getOutputStream();

同时，创建socket时需要开一个子线程，而不能直接在主线程中完成，否则会报错。当接收来自树莓派服务器的消息时，需要刷新TextView，而刷新TextView的操作不能直接在子线程中完成，需要用Handler来实现，否则会报错，提示view只能由源线程来更改整个项目需要先启动树莓派，然后手机连上树莓派的WIFI热点。

