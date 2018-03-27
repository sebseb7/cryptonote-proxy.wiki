Installation guide for cryptonote-proxy (by seb)

https://github.com/sebseb7/cryptonote-proxy

Author: https://github.com/sebseb7

Windows 10 x64

***

Download and install the latest nodejs version from https://nodejs.org/en/

![](https://imgur.com/Seky79x.png)

Download and install Git for Windows - https://git-scm.com/download/win

During package installation, deselect the both options as shown (we don’t need that)

![](https://imgur.com/ryZHWQk.png)

Use Git from Windows Command Prompt

![](https://imgur.com/87rQphG.png)

Then everything else, is just next, next, next and install.

Now open command prompt by going Search, type cmd, enter

Then git clone https://github.com/sebseb7/cryptonote-proxy.git

![](https://imgur.com/GZ9dMCY.png)
![](https://imgur.com/LTo1cOt.png)

Cd to the cryptonote-proxy source directory and run npm update

![](https://imgur.com/ms4ZI52.png)

Go to directory of cryptonote-proxy, and make a duplicate copy of config.json

![](https://imgur.com/XIWBSx8.png)

Open it with your fav notepad, and edit the pool setting

![](https://imgur.com/W1zShlC.png)

Save the config.json

To run the proxy, double click run.sh

![](https://imgur.com/nGAppJJ.png)

At this point of time, you can open the browser and the address would be http://localhost:2350

If you are opening from another computer within the local network (eg. 192.168.253.x network),

Use http://192.168.253.111:2350 (if your proxy server IP is 192.168.253.111)
If you can see this page, congratulations!

![](https://imgur.com/5yMlSE8.png) 

Now we have to configure miner config to use proxy server.
For example i’m using XMRIG in this case.

![](https://imgur.com/hkLmXUb)

Now run the miner 

![](https://imgur.com/u2PeJhK.png)

At the end of the tutorial. Now you are able to enjoy the switching from coin to coin with just 1 single mouse click. 
Thank you!

