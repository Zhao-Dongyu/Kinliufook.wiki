# Reference

USB网络摄像头的测试，参考了[如何在树莓派上安装USB网络摄像头](https://linux.cn/article-5312-1.html)

MJPG-streamer的安装，参考了[树莓派上MJPG-streamer的安装过程](http://shumeipai.nxez.com/2017/05/14/raspberry-pi-mjpg-streamer-installation.html)

# About

MJPG-streamer是一个优秀的开源project，它可以通过HTTP的方式访问linux上面的兼容摄像头，从而做到远程视频传输的效果。

## 1.主函数

在main函数里面首先是实现命令输入解析，对一些信号的处理，主要是SIG_PIPE和SIG_INT：

    /* ignore SIGPIPE (send by OS if transmitting to closed TCP sockets) */
    signal(SIGPIPE, SIG_IGN);

    /* register signal handler for <CTRL>+C in order to clean up */
    if (signal(SIGINT, signal_handler) == SIG_ERR) {
        LOG("could not register signal handler\n");
        closelog();
        exit(EXIT_FAILURE);
    }

忽略掉SIG_PIPE信号，做Linux通信的一般都这么做，否则当出现Pipe broken时，程序会自动退出。 
然后就是为SIG_INT添加处理函数。

## 2.数据采集

对摄像头参数设置和初始化，设置的参数，有摄像头设备，采集的分辨率，采集速度、格式以及压缩的JPEG的质量。

根据不同的数据格式，分别拷入到不同的buffer中，根据采集的数据格式判断是否需要压缩为JPEG。

    /*
    * If capturing in YUV mode convert to JPEG now.
    * This compression requires many CPU cycles, so try to avoid YUV format.
    * Getting JPEGs straight from the webcam, is one of the major advantages of
    * Linux-UVC compatible devices.
    */
    if (videoIn->formatIn == V4L2_PIX_FMT_YUYV) {
        DBG("compressing frame\n");
        pglobal->size = compress_yuyv_to_jpeg(videoIn, pglobal->buf, videoIn->framesizeIn, gquality);
    } else {
        DBG("copying frame\n");
        pglobal->size = memcpy_picture(pglobal->buf, videoIn->tmpbuffer, videoIn->buf.bytesused);
    }

## 3.数据传输

run函数中，创建了服务器thread

    /* create thread and pass context to thread function */
    pthread_create(&(servers[id].threadID), NULL, server_thread, &(servers[id]));
    pthread_detach(servers[id].threadID);

pthread_detach()即主线程与子线程分离，子线程结束后，资源自动回收。在线程函数头加上 pthread_detach(pthread_self())的话，线程状态改变，在函数尾部直接 pthread_exit线程就会自动退出。省去了给线程擦屁股的麻烦。

设置的最多listen 10个client，为accept的每一个client创建单独的线程，用于处理请求和发送数据。

在send_stream中，发送已经处理好的JPEG数据流：

    memcpy(frame, pglobal->buf, frame_size);
    DBG("got frame (size: %d kB)\n", frame_size / 1024);

    DBG("sending frame\n");
    if( write(fd, frame, frame_size) < 0 ) break;


# Steps

此处摄像头建议选取USB摄像头，如罗技。采用树莓派官方摄像头会多几个步骤。

#### 一、测试摄像头是否可用

检查USB摄像头是否被检测到，会显示摄像头的型号
` lsusb`

安装fswebcam，一个小型摄像头程序

`sudo apt-get install fswebcam`
 终端中运行下面的命令来抓去一张来自摄像头的照片：
` fswebcam –no-banner -r 640×480 image.jpg`
 之后会在该目录项找到对应图片

#### 二、使用MJPG-streamer

 安装必要的库

``` sudo apt-get update
 sudo apt-get install subversion
 sudo apt-get install libjpeg8-dev
 sudo apt-get install imagemagick
 sudo apt-get install libv4l-dev
 sudo apt-get install cmake
 sudo apt-get install git```
```

git开源的project到本地，编译
``` 
 sudo git clone https://github.com/jacksonliam/mjpg-streamer.git
 cd mjpg-streamer/mjpg-streamer-experimental
 make all
 sudo make install
```

启动USB摄像头
` ./mjpg_streamer -i "./input_uvc.so" -o "./output_http.so -w ./www"`

打开网页
 http://raspberry-ip-address:8080/?action=stream
 如：http://192.168.2.109:8080/?action=stream

效果不错。