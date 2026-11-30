# docker.container.setup

1.) Setting up enviroment
Before docker can be installed, a VM first was set up within a prox-mox manager and configured.

2.) Downloading Docker
As the regular apt install of docker is frequently behind the main up to date version of Docker, it is advised to install Docker through this method instead.
By running the following commands, you are able to properly install the program with the latest updated versions
```export DISTRO=ubuntu

sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL "https://download.docker.com/linux/${DISTRO}/gpg" -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Running this code allows the program to securely download and verify that the docker components that are to be downloaded and built are all specifically for your distribution and are all securely grabbed from docker.

3.) Verify install
To verify that the install worked properly, we will run the following command:
```
sudo systemctl enable --now docker
```
Running this command, it will tell us if systemctl recognizes docker, and if it does and runs, the install was successful.
We will also run the following to verify that docker's containers are able to generate and run properly.
```
sudo docker run --rm hello-world
```
If it works, you will see a hello message from the example container that states what was done to run the program.
For ease, you can also run these commands to allow your user account to run docker commands without the sudo prefix

4.) Installing DockerSamples example voting app
First you will need to make sure you install git to download the docker examples properly. In addition, adding a new group and adding it to your user to remove the sudo requirements for docker.
```
sudo apt-get update && sudo apt-get install -y git curl
sudo usermod -aG docker $USER
newgrp docker
```
Next, you will need to git clone the docker voting app sample and enter that directory.
```
git clone https://github.com/dockersamples/example-voting-app.git
cd example-voting-app
```
You will then have docker compose build the container apps neccesary for the voting apps to function.
```
docker compose up -d --build
```
Finally, you will need to expose the ports 8080 and 8081 to the firewall to allow the voting app to be accessed.
```
sudo ufw allow 8080/tcp
sudo ufw allow 8081/tcp
```
You should now be able to access the voting app on the following address.
```
Voting app: http://<VM_IP>:8080
Results app: http://<VM_IP>:8081
```
5.) Docker restart persistence 
We now need to make sure that docker and our containers will reboot upon the main device being shut down. 
First, we will check docker itself.
```
systemctl is-enabled docker
```
If it outputs enabled, docker is good and persistent on resets.
If not, run the following command to have systemctl enable docker
```
systemctl enable docker
```
Now we will inspect the containers themself. This command will output a list of all the modules and their restart policies.
```
docker inspect -f "{{.Name}} -> {{.HostConfig.RestartPolicy.Name}}" $(docker ps -aq)
```
Any container that does not have always or unless-stopped does not survive a reboot. For containers that do not have this set, we can set these docker modules to work on reboot.
```
docker update --restart unless-stopped <container_name_or_id>
```
This needs to be done for every individual docker module present.


# arch.linux.install

Acquiring a 2026.10.01 ISO distribution of Arch Linux, I choose to utilize ProxMox to create an Arch VM.

1.) Generating the Proxmox VM profile
In generating the Proxmox VM, we gave the VM the latest 2026.10.01 ISO, 2 cores, 2 GB ram, and 32GB of disk space

2.) Booting the VM
We then proceed to boot the VM up inside proxmox, then once running connect into the Proxmox vnc to go through the arch linux install.

3.) Confirming boot mode
By running **cat /sys/firmware/efi/fw_platform_size** we are able to verify we are in BIOS mode without a proper VM instillation currently installed.

4.) Confirming Clock
To prevent desync issues later on, we will run **timedatectl** to verify that we have the correct time and date sync.

5.) Partitioning Disk
We will run **fdisk -l** to list out the locations of the physical disks present in our enviroment. We will then run **fdisk [insert disk path]** to enter the fdisk util. We will create 3 partitions of sizes 1GB, 4GB, and 27GB correspondingly with types EFI, Linux Swap, and Linux.

6.) Mounting disks
We now need to mount all 3 partitions to enable full instillation. We will mount our SDA1 (1GB) to /mnt/boot, enable SDA2 (4GB) with swapon, and mount our SDA3 root (27GB) to /mnt.

7.) Installing Arch
Now we need to actually install ArchLinux to our device's storage. This can be done by running the command **pacstrap -K /mnt base linux linux-firmware** to gather the base packages needed for arch linux to work.

8.) Configuring system
Next to configure this system after we download it. 
First, we need to make some fstab files and copy over some boot EFI files we generate from deploying the limine bootloader into your boot partition. 
We then need to edit some bootmgr commands, using **efibootmgr --create --disk /dev/sda --part 1 --label "Arch Linux" --loader "\\EFI\\Linux\\arch-linux.efi" --unicode** to set the bootloader to now link to our newly installed OS. We then reboot the device.

9.) Booting to OS
Now that we have an OS installed on our device, we now need to change the boot order of the devices, from our image to our drive. After we have done this in proxmox, we now restart our device and boot into our OS.

10.) Setting Up Accounts
First, we use the **useradd -m -s /bin/bash [username] command** to create the accounts codi and user.
Running **passwd [username]** to assign a password.
Then using **usermod -aG wheel [username]** to assign sudo permissions.
also installing and enabling the sudo package from packman to give **wheel** group sudo permissions.

11.)Installing a new shell
I am installing the zsh shell. To do so I run the pacman install command using the title "zsh". I then run the command zsh to be able to utilize this new shell.

12.) Installing SSH
You then install your SSH tunneling capability with pacman's openssh package. You then start and enable sshd with the systemctl utility. 

13.) Terminal colors
Adding colors to the zsh shell, I download the grml-zsh-config file, and copy that configuration file into my zshrc config file. Setting this shell as the default as well.

14.) Desktop enviroment
Given the system we are utilizing is a qemo agent, we need to install a large number of packages for this to work.
First, we need to download the actual desktop enviroment files itself. 
First, these packages are installed **networkmanager pipewire pipewire-pulse wireplumber**.
We then install LXQt itself from the packages **lxqt openbox breeze-icons sddm qterminal pcmanfm-qt nm-tray pavucontrol-qt**.
We then have to install a qemu agent, so these packages are installed **qemu-guest-agent xord-server xf86-video-fbdev xf86-video-vesa**. Enabling **systemctl enable --now qemu-guest-agent**.
LightDM and GTKgreeter are installed as well, **lightdm lightdm-gtk-greeter** enabling lightdm and disabling sddm. **openbox lxqt-session** are also installed to help as a window manager.
**sudo systemctl start lightdm** is now ran to set a display target. The desktop enviroment is now shown.
