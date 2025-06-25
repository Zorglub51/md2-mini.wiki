Backup your console first !  
See instructions in links using hakchi dumper  

With console in FEL mode:  
``sunxi-fel.exe -v -p write 0x2000 fes1.bin``  
``sunxi-fel.exe -v -p exe 0x2000``  
``sunxi-fel.exe -v -p write 0x43800000 boot.img.tftp.cpio.xz``  
``sunxi-fel.exe -v -p write 0x47000000 uboot.bin``  
``sunxi-fel.exe -v -p exe 0x47000000``  

Then you can FTP and SSH at 169.254.13.37 while the console is connected to the PC via USB  
Root / no password