## Download and configure ubuntu 
### Download ubuntu
Go to https://ubuntu.com/download/desktop and download Ubuntu 20.04.x.x LTS

![](https://awesomescreenshot.s3.amazonaws.com/image/1825053/7897513-071f9bf8ac38de87874a2da209286cf7.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJSCJQ2NM3XLFPVKA%2F20210504%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20210504T102701Z&X-Amz-Expires=28800&X-Amz-SignedHeaders=host&X-Amz-Signature=98a5c9fd18d4d143e3637eb019ebad2a19e3be9f33fee80034050684d72de4ca)

### Create bootable usb and configure ubuntu
Go to https://ubuntu.com/tutorials/create-a-usb-stick-on-windows#1-overview and follow instructions.

### Install and configure ubuntu with newly created USB drive
* Insert usb to the system which you want to configure and restart system.
* At the restart time select USB as boot device, By pressing appropriate key (Most cases : Tab / F9 / DELETE).
* Click `install Ubuntu` button once ask and then follow instruction.

### Update System
Run below two commands from terminal to update system.

`sudo apt-get update`

`sudo apt-get upgrade`

