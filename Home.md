1.VTD安装包主要有两个，一个是vtd.2.2.0.Base.20181231，另一个是vtd.2.2.0.addOns.ROD64b.2.1.Standard_Dongle_20181228.把这两个文件夹解压到同一个文件夹下。
2.把license文件放到/bin目录下重命名为license.dat.
3.用文本编辑器打开 vtdStart.sh，在最后一行添加export VI_LIC_DEVICE=主机名，并保存
4.转到Runtime/Tools/Installation,使用指令./checkLibs_Ubuntu.sh.,查看运行结果，把not found的lib一项一项安装好。ubuntu18.04版本需要注意一下：VTD.2.x:
sudo apt-get install xterm freeglut3 openssh-server synaptic nfs-common mesa-utils xfonts-75dpi libusb-0.1-4 libpng12
sudo apt-get update
通常libpng12会找不到那就跑下sudo apt-get install xterm freeglut3 openssh-server synaptic nfs-common mesa-utils xfonts-75dpi libusb-0.1-4
那个libpng12手工下载安装。
Since libpng12 is no longer available in the Ubuntu repository archives, here is the workaround to get it for Ubuntu 18.04
You need to download the libpng12-0 package for your system.
https://packages.ubuntu.com/xenial/amd64/libpng12-0/download
5.验证安装完成：execute bin/vtdStart.sh。此时会跳出taskcontrol的框框，再点击绿色√，点运行，出动画，说明安装成功。
