sudo nano /etc/default/grub
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nomodeset"
Press Ctrl + O



Press Enter



Press Ctrl + X
sudo update-grub
sudo reboot
