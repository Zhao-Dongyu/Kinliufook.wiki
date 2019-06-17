对舵机进行控制

![pin](https://github.com/WolffyAndy/Kinliufook/blob/master/img/pin.jpg)

socket通信流程

![pin](https://github.com/WolffyAndy/Kinliufook/blob/master/img/socket.png)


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
        dutyCycle = angle/18. +3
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
