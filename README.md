# Arch Install Documentation

## Installing Arch Linux

1. Start by downloading the Arch installation image and loading it into the VM.
2. Use the `ip link` command to ensure you are connected to the internet.
3. Partition the virtual hard disk using `fdisk`. I created an MBR table with two partitions:
   - A **swap** partition, 4 GiB in size
   - The **root** partition, 28 GiB in size

   I formatted the respective partitions afterwards using `mkfs`, then mounted the partitions to their respective directories.
4. After the disk is properly set up, install all of the necessary firmware and packages to make the system run. I used the wiki's basic packages from this command:

   ```bash
   pacstrap -K /mnt base linux linux-firmware
   ```

5. Generate an fstab file to get the needed filesystems for the system.
6. Use `arch-chroot` to access the newly created system so you can set up additional configuration, like setting a root password and installing a bootloader.

## Installing the Bootloader (GRUB)

The bootloader I went with was GRUB, as it is the one I am most familiar with. Create the boot files on the disk using:

```bash
grub-install --target=i386-pc /dev/sdX
grub-mkconfig -o /boot/grub/grub.cfg
```

After the system restarts, you will be put into the GRUB loader prompt, where you can boot into the new Arch install using the following commands:

```
set root=(hd0,msdos2)
linux /boot/vmlinuz-linux root=/dev/sda2 ro
initrd /boot/initramfs-linux.img
boot
```

This is where the Arch installation wiki ends and you can begin to install a desktop environment.

## Installing a Desktop Environment (Xfce)

I went with Xfce, as it is lightweight and a popular choice. It is very easy to install once everything else is set up:

1. Install the necessary packages:

   ```bash
   sudo pacman -S xfce4 xfce4-goodies xorg-server xorg-xinit
   ```

2. Create a config file (`~/.xinitrc`) with the line:

   ```bash
   exec startxfce4
   ```

3. Enter `startx` into the console.

## Post-Install Modifications

After the desktop environment is installed, you can make the following modifications to the environment.

### 1. Create user accounts with sudo permissions

Create a **user account** for **yourself** and **codi** with **sudo** permissions (for example purposes).

- Open the terminal and run `useradd -m -G wheel` for both **charlie** and **codi**:

  ```bash
  useradd -m -G wheel charlie
  useradd -m -G wheel codi
  ```

- Adding these accounts to the `wheel` group gives them administrator permissions within the system.
- Use the `passwd` command to assign passwords for these accounts:

  ```bash
  passwd charlie
  passwd codi
  ```

### 2. Install a different shell

Install a **different shell** other than bash, such as zsh or fish.

- Install zsh:

  ```bash
  pacman -S zsh zsh-completions
  ```

- Set zsh as the shell for the charlie and codi accounts:

  ```bash
  chsh -s /usr/bin/zsh charlie
  chsh -s /usr/bin/zsh codi
  ```

### 3. Install SSH

Install **SSH** by adding the package and enabling the service:

```bash
pacman -S openssh
systemctl enable --now sshd
```

### 4. Add color coding to the terminal

Add **color coding** to the terminal (like you see in the archiso during installation).

- This requires installing the same config as the archiso. It should work automatically with zsh:

  ```bash
  pacman -S grml-zsh-config
  ```

### 5. Boot into the GUI desktop environment

Set the system to **boot into the GUI** desktop environment.

- This requires installing a display manager compatible with Xfce. Enter the following commands to install and enable the manager:

  ```bash
  pacman -S xorg-server xfce4 xfce4-goodies lightdm lightdm-gtk-greeter
  systemctl enable lightdm
  systemctl set-default graphical.target
  ```

- A reboot is required for it to take effect.

### 6. Add shell aliases

Add a few **aliases** to your shell configuration file.

- Edit the `~/.zshrc` file in each user's home directory.
- Here are a few examples I used that can be written directly into the file with an editor like `nano`:

  ```bash
  alias grep='grep --color=auto'
  alias update='sudo pacman -Syu'
  alias c='clear'
  alias ..='cd ..'
  ```

### 7. Add a web browser

- Install chromium by entering the following command:

  ```bash
  sudo pacman -S chromium
  ```
- You can now access it by selecting chromium after clicking the web browser icon on the desktop

