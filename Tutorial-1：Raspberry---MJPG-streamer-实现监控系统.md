# Reference

USB网络摄像头的测试，参考了[如何在树莓派上安装USB网络摄像头](https://linux.cn/article-5312-1.html)

MJPG-streamer的安装，参考了[树莓派上MJPG-streamer的安装过程](http://shumeipai.nxez.com/2017/05/14/raspberry-pi-mjpg-streamer-installation.html)

# About

MJPG-streamer是一个优秀的开源project，它可以通过HTTP的方式访问linux上面的兼容摄像头，从而做到远程视频传输的效果。

主函数
在main函数里面首先是实现命令输入解析，对一些信号的处理，主要是SIG_PIPE和SIG_INT：

    /* ignore SIGPIPE (send by OS if transmitting to closed TCP sockets) */
    signal(SIGPIPE, SIG_IGN);

    /* register signal handler for <CTRL>+C in order to clean up */
    if (signal(SIGINT, signal_handler) == SIG_ERR) {
        LOG("could not register signal handler\n");
        closelog();
        exit(EXIT_FAILURE);
    }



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