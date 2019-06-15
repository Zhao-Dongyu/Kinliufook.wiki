对舵机进行控制

![pin](https://github.com/WolffyAndy/Kinliufook/blob/master/img/pin.png)

附录树莓派代码：

import socket
import time
import sys
import RPi.GPIO as GPIO
import time
GPIO_PIN = 23 
HOST_IP = "192.168.12.1"
HOST_PORT = 7654 
GPIO.setmode(GPIO.BCM)
GPIO.setup(23, GPIO.OUT)    #用到的引脚必须要先setup
GPIO.setup(24, GPIO.OUT) 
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
		data=socket_con.recv(1024)
		if data:
			print(data)
				while True:
				ctlmsg=socket_con.recv(1024)
				if ctlmsg=="device1":
					GPIO_PIN=23
				if ctlmsg=="device2":
					GPIO_PIN=24
					if ctlmsg=="turn_on":
					print("************turn on********")
					GPIO.output(GPIO_PIN,GPIO.HIGH)
				if ctlmsg=="turn_off":
					print("************turn off********")
					GPIO.output(GPIO_PIN,GPIO.LOW)
				if ctlmsg=="exit":
					print("*************exit from device_control************")
					break
				socket_tcp.close()