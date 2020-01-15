```bash

# Create the ISO image from the CD/DVD:
dd if=/dev/sr0 of=/home/ISO/VTOM623c-FR

# Create and prepare the dir to be mounted
mkdir -p /home/shared/VTOM-6.2.3
sudo chmod -R 0775 /home/shared/VTOM-6.2.3
sudo chown -R nobody:nogroup /home/shared/VTOM-6.2.3

# Temporary mount:
sudo mount -o loop /home/ISO/VTOM623c-FR.iso /home/shared/VTOM-6.2.3          
                                         
# To make it persistent,
# edit /etc/fstab and add this line:
/home/ISO/VTOM623c-FR.iso /home/shared/VTOM-6.2.3    iso9660 loop 0 0    

```

