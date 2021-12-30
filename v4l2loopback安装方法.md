# 方法1
$ sudo su
$ apt-get install v4l2loopback-utils
$ cd /usr/src/linux-headers-4.9.108-tegra/kernel/
$ make -C /lib/modules/"$(uname -r)"/build modules_prepare
$ mkdir v4l2loopback
$ cd v4l2loopback
$ git clone https://github.com/umlaeute/v4l2loopback.git
$ cd v4l2loopback
$ make
$ make install
$ modprobe v4l2loopback