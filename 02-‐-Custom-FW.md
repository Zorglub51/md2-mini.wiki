With console in FEL mode:  
``sunxi-fel.exe -v -p write 0x2000 fes1.bin``  
``sunxi-fel.exe -v -p exe 0x2000``  
``sunxi-fel.exe -v -p write 0x43800000 boot.img.tftp.cpio.xz``  
``sunxi-fel.exe -v -p write 0x47000000 uboot.bin``  
``sunxi-fel.exe -v -p exe 0x47000000``  
