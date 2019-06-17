# 通信

## socket通信流程

![pin](https://github.com/WolffyAndy/Kinliufook/blob/master/img/socket.png)

## 用到的函数

socket()，建立socket

bind()，绑定一个socket

listen()，侦听一个socket

accept()，接收一个socket连接请求

connect()，发出一个socket连接请求

send()/sendto()，用于TCP/UDP发送数据

recv()/recvfrom()，用于TCP/UDP接收数据

close()，关闭一个socket

### 部分代码：

    print("Starting socket: TCP...")
    socket_tcp = socket.socket(socket.AF_INET, socket.SOCK_STREAM) 

    print("TCP server listen @ %s:%d!" %(HOST_IP, HOST_PORT) )
    host_addr = (HOST_IP, HOST_PORT)
    socket_tcp.bind(host_addr)
    socket_tcp.listen(1) 
    while True:
        print ('waiting for connection...')
        socket_con, (client_ip, client_port) = socket_tcp.accept()
        print("Connection accepted from %s." %client_ip)
        socket_con.send("Welcome to RPi TCP server!")
        while True:
            ctlmsg=socket_con.recv(1024)
            ……

    socket_tcp.close()

通过socket通信，树莓派即可收到手机端发送的控制命令，根据控制命令进行相应的操作。

# 舵机

舵机（Servo）：由直流电机、减速齿轮组、传感器和控制电路组成的一套自动控制系统。通过发送信号，指定输出轴旋转角度。

与普通直流电机的区别主要在，直流电机是一圈圈转动的，舵机只能在一定角度内转动，不能一圈圈转，普通直流电机无法反馈转动的角度信息，而舵机可以。用途也不同，普通直流电机一般是整圈转动做动力用，舵机是控制某物体转动一定角度用（比如机器人的关节）。

在这里用控制舵机的方式模拟开关门

## 对舵机进行控制

### 树莓派管脚

![pin](https://github.com/WolffyAndy/Kinliufook/blob/master/img/pin.jpg)

挑选适合的管脚，设置模式和工作频率。

伺服电机（舵机）有3个输入引脚，GND、VCC和Signal。

脉冲宽度调制技术（PWM）被应用于舵机的控制，轴的方向由脉冲的持续时间决定。

需要记住的是，舵机转动的方向不是由占空比决定的，而是由脉冲长度 t 决定的。

本舵机使用的PWM频率为 fPWM=50HZ，其对应于的PWM周期 T=20 ms。

脉冲长度 t 和转动方向之间的关系是线性的，但也取决于电机和齿轮的配合。

![pin](https://github.com/WolffyAndy/Kinliufook/blob/master/img/servo.png)

    def setup():
        global pwm
        GPIO.setmode(GPIO.BCM)
        GPIO.setup(18,GPIO.OUT)
        pwm = GPIO.PWM(18,50)
        pwm.start(0)
        time.sleep(1)

修改PWM占空比，操控舵机。本舵机为0.5~1.5ms，故公式为angle/18. + 2.5

    def setServoAngle(angle):
        dutyCycle = angle/18. +2.5
        pwm.ChangeDutyCycle(dutyCycle)
        time.sleep(1)

附录树莓派代码：

    import socket
    import time
    import sys
    import RPi.GPIO as GPIO
    import time
    HOST_IP = "192.168.43.58"
    HOST_PORT = 7654 
    def setup():
        global pwm
        GPIO.setmode(GPIO.BCM)
        GPIO.setup(18,GPIO.OUT)
        pwm = GPIO.PWM(18,50)
        pwm.start(0)
        time.sleep(1)

    def setServoAngle(angle):
        dutyCycle = angle/18. + 2.5
        pwm.ChangeDutyCycle(dutyCycle)
        time.sleep(1)

    setup()
    print("Starting socket: TCP...")
    socket_tcp = socket.socket(socket.AF_INET, socket.SOCK_STREAM) 
    print("TCP server listen @ %s:%d!" %(HOST_IP, HOST_PORT) )
    host_addr = (HOST_IP, HOST_PORT)
    socket_tcp.bind(host_addr)
    socket_tcp.listen(1) 
    while True:
        print ('waiting for connection...')
        socket_con, (client_ip, client_port) = socket_tcp.accept()
        print("Connection accepted from %s." %client_ip)
        socket_con.send("Welcome to RPi TCP server!")
        while True:
            ctlmsg=socket_con.recv(1024)
            if ctlmsg=="1":
                print("Open the door...")
                setServoAngle(150)
            if ctlmsg=="0":
                print("Close the door...")
                setServoAngle(20)
    socket_tcp.close()
