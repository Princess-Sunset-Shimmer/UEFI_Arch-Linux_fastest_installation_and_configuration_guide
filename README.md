minimal **/\rch Linux** installation starting right now\
[installation](#installation "goto installation")\
[configuration](#configuration "goto configuration")
# installation
- step 0: [Make bootable USB and Boot live environment](#Make-bootable-USB-and-Boot-live-environment "goto Make-bootable-USB-and-Boot-live-environment")
- step 1: [Partition, Format, Mount and genfstab for your drive](#Partition,-Format,-Mount-and-genfstab-for-your-drive "goto Partition,-Format,-Mount-and-genfstab-for-your-drive")
- step 2: [connect internet](#connect-internet "goto connect-internet")
- step 3: [install Arch Linux](#install-Arch-Linux "goto install-Arch-Linux")
- step 4: [install Bootloader and enable Microcode updates](#install-Bootloader-and-enable-Microcode-updates "goto install-Bootloader-and-enable-Microcode-updates")
- step 5: [finish the installation](#finish-the-installation "goto finish-the-installation")
## .Make bootable USB and Boot live environment
- goto [official download page](https://archlinux.org/download/) to download **iso_file**
- check file SHA256 and BLACKE2b
```c
        sha256sum /directory/archlinux.iso
```
```c
        b2sum /directory/archlinux.iso
```
then verify their outputs matched the official hash
- use either **GUI-Utility** like `rufus` and `etcher` or **CLI-Utility** `dd` to write your **image_file** to your ***USB-Flash-Drive***
```c
        dd if=/directory/archlinux.iso of=/dev/usb_flash_drive_file_name status=progress
```
- boot your built ***Bootable-USB*** then select `*Arch Linux install medium (x86_64, UEFI)`
## .Partition, Format, Mount and genfstab for your drive
- create new partition for drive
    - use `lsblk` to know your **Drive-Name** first, then
    - use `cfdisk` TUI-Partition-Editor to open your Drive, then select `GPT`
    - then create Partition on your Drive as suggested as table below

| Partition             | Mount on       | Size           | Purpose                                  |
| :-------------------- | :------------- | :------------- | :--------------------------------------- |
| /dev/your_drive_name1 | `/boot`        | `512M` minium  | for Kernel, Bootloader, EFI and Firmware |
| /dev/your_drive_name2 | [SWAP]         | `512M` minium  | for Swaping                              |
| /dev/your_drive_name3 | `/`            | rest of drive  | for whole /\rch base                     |
- - - -
`note`: Arch `/boot` doesn't require dedicated_partition, but systemd_boot requires dedicated_partition\
`note`: you can make **[SWAP]** partition as twice bigger as your ***Total-System-Memory-Size***\
use `grep MemTotal /proc/meminfo` to check your ***Total-System-Memory-Size***\
`note`: if you have ***Multiple-Fast-Drives***, then create multiple smaller **[SWAP]** partitions on Multiple-Fast-Drives instead of using one giant **[SWAP]** partition on Single-Drive
- - - -
- format partions
```c
        mkfs.fat -F 32 /dev/your_drive_name1
        mkswap /dev/your_drive_name2
        mkfs.ext4 /dev/your_drive_name3
```
- mount partitions
```c
        mount /dev/your_drive_name3 /mnt
        mount --mkdir /dev/your_drive_name1 /mnt/boot
        swapon /dev/your_drive_name2
```
- - - -
`note`: the **Order** to mount your Partitions or Drives must obay the **Hierarchy** of File-System.\
mount `/` ***Root-Partition*** to `/mnt` first, then mount ***Sub-Partition*** next, and so on
- - - -
- generate [fstab](https://wiki.archlinux.org/title/fstab) ( File System TABle ) file
```c
        mkdir /mnt/etc
        genfstab -U /mnt > /mnt/etc/fstab
```
- - - -
`note`: you can use `chattr +i /mnt/etc/fstab` to make fstab immutable for protect fstab be changed by malware
- - - -
## .connect internet
***--Just-Wire-In-->***
## .install Arch Linux
- install essential packages
```c
        pacstrap -K /mnt base linux linux-firmware sof-firmware amd-ucode networkmanager
```
- - - -
[base](https://archlinux.org/packages/core/any/base/) is minimal Arch_Base\
[linux](https://archlinux.org/packages/core/x86_64/linux/) is kernel. Arch_Base + Linux_Kernel = Arch_Linux\
you can omit [linux-firmware](https://archlinux.org/packages/core/any/linux-firmware/) if you install Arch_Linux on `VirtualBox`\
[sof-firmware](https://archlinux.org/packages/extra/x86_64/sof-firmware/) for some newer laptops to get Working-Audio, it's **Optional** for Minimal-System to get Working-Audio\
[amd-ucode](https://archlinux.org/packages/core/any/amd-ucode/) provides `AMD microcode`. instead use [intel-ucode](https://archlinux.org/packages/extra/any/intel-ucode/) if you use **intel** chip\
you can omit [networkmanager](https://archlinux.org/packages/extra/x86_64/networkmanager/) if you only use `systemd [ o < ]` to configure network\
by this step, you can install other packages such as ***dust, btop, vim, tmux, calc, gcc, cmatrix, fastfetch, wget, transmission-cli, elinks, mpv*** and whatever you need
- - - -
## .install Bootloader and enable Microcode updates
- write your ***Boot-Entry-File*** for Boot-Loader
```c
        mkdir -p /mnt/boot/loader/entries
        vim /mnt/boot/loader/entries/arch.conf
```
example minimal **Entry-File** contents:
```
linux /vmlinuz-linux
initrd /amd-ucode.img
initrd /initramfs-linux.img
options root=UUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX rw
```
`linux` takes path to kernel; path is relative to ESP mount point\
`initrd` [initial ram disk](https://en.wikipedia.org/wiki/Initial_ramdisk); you need to load ***amd-ucode.img*** xor ***intel-ucode.img*** to RAM first before load ***initial-ram-file-system*** image\
`options` takes **Kernel-Parameters**; `root=` set device to support up `\`; replace `UUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX` to your own `/` ***Root-Partition-UUID***;\
which you can find it in previously generated ***fstab*** file, or you can run `findmnt -n -o UUID /` to show it

- write your ***Systemd-Boot*** Config-File
```c
        vim /mnt/boot/loader/loader.conf
```
example minimal **Systemd-Boot** Config-File contents:
```c
default arch.conf
editor no
```
this set ***Default-Entry-File*** to previously wrote ***arch.conf***, and no ***Boot-Entry-Editor***.\
you can write more Entry-Files with more Kernels than just one
- install ***Systemd-Boot-Loader***
```c
        arch-chroot /mnt
        bootctl install
```
## .finish the installation
- set **Root-Password**
```c
        passwd
```
- reboot
```
        exit
        reboot
```
congratulation, minimal **/\rch Linux** is successfully installed.\
you can login as `root` and configure your brand new **/\rch Linux** now
# configuration
- [user setup](#user-setup "goto user-setup")
- [network](#network "goto network")
- [PACkage MANager](#PACkage-MANager "goto PACkage-MANager")
- [improve Booting performance](#improve-Booting-performance "goto improve-Booting-performance")
- [improve Storage performance](#improve-Storage-performance "goto improve-Storage-performance")
- [improve Memory performance](#improve-Memory-performance "goto improve-Memory-performance")
- [improve CPU performance](#improve-CPU-performance "goto improve-CPU-performance")
- [language and timezone](#language-and-timezone "goto language-and-timezone")
- [sound system](#sound-system "goto sound-system")
- [make linux console more awesome and cooler](#make-linux-console-more-awesome-and-cooler "goto make-linux-console-more-awesome-and-cooler")
- [bash configuration and command alias](#bash-configuration-and-command-alias "goto bash-configuration-and-command-alias")
- [other packages](#other-packages "goto other-packages")
## .user setup
- set **hostname**
```lua
        echo 'your_new_hostname' > /etc/hostname
```
you can set your hostname as `localhost`, this is a general hostname that enhance privacy\
you can optionally use `chattr +i /etc/hostname` to make hostname immutable for protect your hostname from being changed by malware
- create **Unpriviliged-User**
```c
        useradd -m your_user_name
        passwd user_name
```
remove all `.bash*` for this Unprivileged-User
then switch to Unpriviliged-User and create `.config` directory
```py
        rm -f /home/your_user_name/.bash*
        su -c "mkdir /home/your_user_name/.config" your_user_name
```
then add Unpriviliged-User to Secondary-Group `audio,video,storage`
```py
        usermod -aG audio,video,storage your_user_name
```
## .network
- Auto-Start [network manager](https://archlinux.org/packages/extra/x86_64/networkmanager/)
```
        systemctl enable NetworkManager
        systemctl restart NetworkManager
        nmtui
```
- - - -
`note`: the **Connection-Config-File** generated by `nmtui` is placed at `/etc/NetworkManager/system-connections`
- - - -
- increase Level of MAC-Address-Randomization

create a file to `\etc\NetworkManager\config.d\name_file_whatever_you_like.conf`\
with Contents Below:
```
[connection-mac-randomization]
ethernet.cloned-mac-address=random
wifi.cloned-mac-address=stable
```
- use [dnscrypt-proxy](https://archlinux.org/packages/extra/x86_64/dnscrypt-proxy/) to enhance DNS resolve

install ***dnscrypt-proxy***
```c
        pacman -Syu dnscrypt-proxy
```
- - - -
`note`: default config file `/etc/dnscrypt-proxy/dnscrypt-proxy.toml` works well out of box, you can optionally config it as your need
- - - -
rewrite `/etc/resolv.conf` with contents below
```asm
nameserver 127.0.0.1
 options edns0 ndots:1 single-request-reopen
```
and make `/etc/resolv.conf` immutable
```c
       chattr +i /etc/resolv.conf
```
now enable and restart ***dnscrypt-proxy*** service to use it
```
        systemctl enable dnscrypt-proxy
        systemctl restart dnscrypt-proxy
```
- generate [hblock](https://github.com/hectorm/hblock) Hosts-File
```c
        pacman -Syu hblock
        hblock
```
you can manually update `/etc/hosts` file by run `hblock` again\
or you can enable `hblock.timer` for Auto-Update
```py
        systemctl enable hblock.timer
```
- improve network **Performance** and **Security**
```lua
net.core.netdev_max_backlog=16384
net.core.somaxconn=8192
net.core.default_qdisc=cake
net.core.rmem_default=16777216
net.core.rmem_max=33554432
net.core.wmem_default=16777216
net.core.wmem_max=33554432
net.core.optmem_max=65536
net.ipv4.ip_local_port_range=30000 65535
net.ipv4.udp_rmem_min=8192
net.ipv4.udp_wmem_min=8192
net.ipv4.tcp_rmem=8192 262144 536870912
net.ipv4.tcp_wmem=8192 262144 536870912
net.ipv4.tcp_fastopen=3
net.ipv4.tcp_max_syn_backlog=8192
net.ipv4.tcp_max_tw_buckets=2000000
net.ipv4.tcp_tw_reuse=1
net.ipv4.tcp_fin_timeout=10
net.ipv4.tcp_slow_start_after_idle=0
net.ipv4.tcp_keepalive_time=60
net.ipv4.tcp_keepalive_intvl=10
net.ipv4.tcp_keepalive_probes=6
net.ipv4.tcp_mtu_probing=1
net.ipv4.tcp_sack=1
net.ipv4.tcp_congestion_control=bbr
net.ipv4.tcp_syncookies=1
net.ipv4.conf.default.rp_filter=1
net.ipv4.conf.all.rp_filter=1
net.ipv4.conf.all.accept_redirects=0
net.ipv4.conf.all.send_redirects=0
net.ipv4.conf.default.accept_redirects=0
net.ipv4.conf.default.send_redirects=0
net.ipv4.conf.all.secure_redirects=0
net.ipv4.conf.default.secure_redirects=0
net.ipv4.icmp_echo_ignore_all=1
```
add Above-Contents to your `/etc/sysctl.d/99-sysctl.conf` file; then
```c
        sysctl -p /etc/sysctl.d/99-sysctl.conf
```
## .PACkage MANager
- basic improvement

edit `/etc/pacman.conf` file:\
uncomment `ParrallelDownloads = 5` and Change the Number as you Wish\
add `ILoveCandy`\
add below `pacman() alias` to your `/etc/bash.bashrc` file:
```bash
pacman() {
  command echo -e "\e[0;34;40m -===================================================================-
  \e[0;31;40m ,-.\e[0;36;40m   _ __   __ _  ___ _ _ __   __ _ _ _    \e[1;33;40m,--.
  \e[0;31;40m| OO|\e[0;36;40m | '_ \\ / _\` |/ __| ' \`  \`:/ _\` | ' \`: \e[1;33;40m/ _,-\` ,-. ,-. ,-. ,''.
  \e[0;31;40m|   |\e[0;36;40m | |_) | (_| | (__| || || | (_| | || | \e[1;33;40m\\  \`-, '-' '-' '-' '..'
  \e[0;31;40m'^^^'\e[0;36;40m | .__/ \\__,_|\\___|_||_||_|\\__,_|_||_|  \e[1;33;40m\`--'
       \e[0;36;40m |_|\e[0;34;40m
 -===================================================================-\e[m"
  case $1 in
    upgrade|update)
      shift 1; command pacman --color=always -Syyu $@ ;;
    install)
      shift 1
      if [[ $@ == *.pkg.tar.zst* ]]
        then command pacman --color=always -U $@
        else command pacman --color=always -S $@
      fi ;;
    remove|purge|uninstall)
      shift 1; command pacman --color=always -Runs $@ ;;
    autoremove)
      local orph="$(command pacman -Qdtq)"
      if [[ -n $2 ]] || [[ -n $orph ]]
        then shift 1; command pacman --color=always -Runs $@ $orph
        else echo ' 0 package removed'
      fi ;;
    clean)
      shift 1; command pacman --color=always -Scc $@ ;;
    search)
      case $2 in
        group|--group)
          shift 2; command pacman --color=always -Sgg $@
        *)
          shift 1; command pacman --color=always -Ss $@
      esac ;;
    info|show)
      shift 1; command pacman --color=always -Sii $@ ;;
    list)
      case $2 in
        explicit|--explicit|user-installed|--user-installed|manual-installed|--manual-installed)
          shift 2
          if [[ -z $@ ]]
            then command pacman --color=always -Qe
            else command pacman --color=always -Qlkk $@
          fi ;;
        all|--all|installed|--installed)
          shift 2
          if [[ -z $@ ]]
            then command pacman --color=always -Qs
            else command pacman --color=always -Qlkk $@
          fi ;;
        orphan)
          shift 2; command pacman --color=always -Qdt $@ ;;
        group)
          shift 2; command pacman --color=always -Qg $@ ;;
        *)
          shift 1
          if [[ -z $@ ]]
            then command pacman --color=always -Qs
            else command pacman --color=always -Qlkk $@
          fi ;;
      esac ;;
    version|--version|-V)
      command pacman -V\
        | GREP_COLORS='ms=01;33' command grep --color=always "\.\|-\|/\|_\|'\|" \
        | GREP_COLORS='ms=01;33' command grep --color=always '\\\|' ;;
    help|--help|-h)
      shift 1; [[ -z $@ ]] && command echo -e "\e[0;32;40mnew pacman alias:\e[0;34;40m_______________________|________________\e[m
    pacman upgrade [package(s)]\e[0;34;40m.........|..\e[mupgrade System and install New Package
    pacman install <package(s)>\e[0;34;40m.........|..\e[minstall New Package
    pacman remove <package(s)>\e[0;34;40m..........|..\e[mpurge Package and Dependency
    pacman autoremove [package(s)]\e[0;34;40m......|..\e[mremove Package and Orphan
    pacman clean\e[0;34;40m........................|..\e[mclean all cach
    pacman search [keyword(s)]\e[0;34;40m..........|..\e[msearch by keyword
    pacman info [package(s)]\e[0;34;40m............|..\e[mshow detail info of package
    pacman list [package(s)]\e[0;34;40m............|..\e[mlist all installed package
    pacman list explicit [package(s)]\e[0;34;40m...|..\e[mlist all explicit installed package
    pacman list orphan [package(s)]\e[0;34;40m.....|..\e[mlist orphan package
    pacman list group [group(s)]\e[0;34;40m........|..\e[mlist package group
    pacman version\e[0;34;40m......................|..\e[mshow pacman version
    pacman help [option(s)]\e[0;34;40m.............|..\e[mshow help sheat of option
\e[0;34;40m----------------------------------------|----------------\e[m"
      command pacman -h $@ | command grep --color=always '\-\|' ;;
    '')
      ;;
    *)
      command pacman --color=always $@ ;;
  esac
}
```
- - - -
`note`: by above `pacman() alias`, you can do ***Additional-Commands*** as below
```lua
INSTALL_PACKAGE:
        pacman upgrade
        pacman install package_name
REMOVE_PACKAGE:
        pacman remove package_name
        pacman autoremove
        pacman clean
QUERY_PACKAGE:
        pacman search keywords
        pacman search group group_name
        pacman info package_name
        pacman list all
        pacman list explicit
        pacman list group
        pacman list orphan
PACMAN_INFORMATION:
        pacman version
        pacman help
```
- - - -
optionally install [pacman-contrib](https://archlinux.org/packages/extra/x86_64/pacman-contrib/) to extend ***pacman*** functionality
```
        pacman -Syu pacman-contrib
```
- reflector

install [reflector](https://archlinux.org/packages/extra/any/reflector/)
```py
        pacman -Syu reflector
```
change `/etc/xdg/reflector/reflector.conf` file contents as suggestion as below
```
--save /etc/pacman.d/mirrorlist
--protocol https
--ipv4
--latest 8
--sort rate
```
auto update Pacman-Mirrorlist
```
        systemctl enable reflector.service reflector.timer
```
- Chaotic-AUR

you can get Good-Packages from [Chaotic-AUR](https://aur.chaotic.cx/) repository\
first, Retrieve and Sign Primary-Key for Chaotic-AUR
```py
        pacman-key --recv-key 3056513887B78AEB --keyserver keyserver.ubuntu.com
        pacman-key --lsign-key 3056513887B78AEB
```
then, install Chaotic-AUR Keyring and Mirrorlist
```lua
        pacman -U 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-keyring.pkg.tar.zst'
        pacman -U 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-mirrorlist.pkg.tar.zst'
```
and Enable Chaotic-AUR repository by append Below-Contents to `/etc/pacman.conf` file
```lua
[chaotic-aur]
Include = /etc/pacman.d/chaotic-mirrorlist
```
the Packages from ***Chaotic-AUR*** might require Packages from ***multilib***\
you might need to enable ***multilib*** too
```lua
[multilib]
Include = /etc/pacman.d/mirrorlist
```
uncomment Above-Contents in `/etc/pacman.conf` file
## improve Booting performance
open `/boot/loader/loader.conf` file\
add Kernel-Parameters `quiet` and `loglevel=0` to `options`
```lua
options root=UUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX rw quiet loglevel=0
```
you can manually update systemd-boot by run command `bootctl update`\
or you can enable `systemd-boot-update` service for Auto-Update
```c
        systemctl enable systemd-boot-update
```
## .improve Storage performance
- trim for SSD
```c
        systemctl enable fstrim.timer
```
- abandon Core-Dump
```lua
kernel.core_pattern=/dev/null
```
add Above-Contents to your `/etc/sysctl.d/99-sysctl.conf` file; then
```c
        sysctl -p /etc/sysctl.d/99-sysctl.conf
```
## .improve Memory performance
- preload

currently, you can Build and Install [preload](https://aur.archlinux.org/packages/preload) from AUR\
or you can install it from [Chaotic-AUR](https://aur.chaotic.cx/)\
then you enable `preload` service
```py
        systemctl enable preload
```
- improve Virtual-Memory performance
```lua
vm.dirty_background_ratio=16
vm.dirty_ratio=32
vm.vfs_cache_pressure=32
```
add Above-Contents to your `/etc/sysctl.d/99-sysctl.conf` file; then
```c
        sysctl -p /etc/sysctl.d/99-sysctl.conf
```
- turn on Swap-Memory-Compression

open `/boot/loader/loader.conf` file\
add `zswap.enabled=1` to `options`
```lua
options root=UUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX rw quiet loglevel=0 zswap.enabled=1
```
## .improve CPU performance
- ananicy cpp

currently, you can Build and Install [ananicy-cpp]() from AUR\
or Install it from [Chaotic-AUR](https://aur.chaotic.cx/)\
then you enable `ananicy-cpp` service
```py
        systemctl enable ananicy-cpp
```
- irq balance
```
        pacman -Syu irqbalance
        systemctl enable irqbalance
```
- turn off [meltdown_spectre_attack](https://meltdownattack.com/) mitigations

open `/boot/loader/loader.conf` file\
add `mitigations=off` to `options`
```lua
options root=UUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX rw quiet loglevel=0 zswap.enabled=1 mitigations=off
```
## language and timezone
these are **optional** configurations
- set language

generate and use your appropriate locale
```py
        echo 'C.UTF-8 UTF-8' > /etc/locale.gen
        locale-gen
        echo 'LANG=C.UTF-8' > /etc/locale.conf
```
replace `C.UTF-8 UTF8` and `C.UTF-8` to your appreciation
- set Console-Font
```py
        ls /usr/share/kbd/consolefonts               # print available bitmap font files
        setfont font_name                            # test font temporary
        echo 'FONT=font_name' >> /etc/vconsole.conf  # set font persistenct
```
Optionally install [terminus-font](https://terminus-font.sourceforge.net/) for more Font choices
```py
        pacman -Syu terminus-font
```
- set Input-Keyboard-Layout
```lua
        echo 'KEYMAP=us' >> /etc/vconsole.conf
```
replace `us` to your appreciate Keyboard-Layout
- timezone

first to list the ***Timezone-File*** you'd like to pickup
```lua
        ls -alh /usr/share/zoneinfo | more
```
then pick one and Symbolically **link** it to `/etc/localtime`
```lua
        ln -sf /usr/share/your_picked_race_zone_file /etc/localtime
```
## .sound system
to get Working-Audio for [alsa]() supported application, you need install [pipewire-alsa]()
```py
        pacman -Syu pipewire-alsa
```
to get Working-Audio for [pulse]() supported application, you need install [pipewire-pulse]()
```py
        pacman -Syu pipewire-pulse
```
you can **Optionally** install [alsa-utils](https://archlinux.org/packages/extra/x86_64/alsa-utils/) for using `alsamixer`
```py
        pacman -Syu alsa-utils
```
- - - -
`note`: installing Sound-System is **Optional** if you don't need Working-Audio
- - - -
## .make linux console more awesome and cooler
- Login-Shell **Top-Bar** and **Background**

change your `/etc/issue` file contents to
```lua
\e[0;0H\e[0;30;45m <\l> [\e[1;36;45m/\\ \e[1;37;45march\e[1;36;45mlinux\e[0;36;45m \r\e[0;30;45m]\e[K\e[m
```
then you can Append below ***User-Login-Text-Art*** into `/etc/issue` file
```lua
\e[1;36m                                  __,.-------..._
\e[0;36m                            ,.-+'"" _,..+++++++._`" +._
\e[0;32m                          ,/" ,.-+'"            '""+-._`'+.
\e[1;32m                        ./" ,/        __,.--+""+--..__ `+. `'+
\e[1;33m                      ,/' ,/      _,-_;:--+''""''+-.._`-. `+. `'
\e[0;33m                     ,/ ,/      /',+'                 '+.`.  `+.`'
\e[0;31m                    ,/ ,/     /'./     ,_.-.++'""'++._   `.`+. `+.`'
\e[1;31m                  ,/' ,/.    /'.'   ./' _,.-++""+--.._`+.  `. +  `.`'
\e[1;35m             ___,/',----.`. /./    /','"     _....._  `+.`.  `.`. `.`'+
\e[0;35m          ,/'"___ /      `.' |.   /,/      ,'       `'.  +.`. `.`   `.`'
\e[0;34m        ,|' ./,__`__ ,_ __ l. ^--' _`.____/.           `.___`. `.`.  `.`+
\e[1;34m       ./  ,l | ,', || v / / ,-.  (_)  _-_   _-_  ,-.  ,---. `. `;`.  `.`+  @
\e[1;36m       '|  'l |_"_"_/^7 / /' | |  | | (_ _) (_ _) | |  ( ^__; `.__;`_   _ `+---.
\e[0;36m        `+. `.       (Y/ /'  |__) |_|  |__)  |__) |__) `.__,' ,-==-. "+"  ,-==-."+.
\e[0;32m           `> `+.     ` /',-+^^^^+-.      ,-====-.     ,-=-.  `.   `. '   /    |;`|;
\e[1;32m      _,.-+"_,--_ `+. ,/''          `.   /       `.   /     |. `.   `.   /    /' /'
\e[1;33m   ,;' ,.-'"     `.  '  /      .     '.  |         ;  |     |;  `.   `. /    /' /'
\e[0;33m  / ,/'            `.  .     .' `.    '; |      .   ; |     |;   `.    v    /' /'
\e[0;31m,',/.'      _._     `..|    /  .  ;    ;.|      |`.  '|     |;    `.   '   /' /'
\e[1;31m| |.      /'   `.    `.|    '--^--     |,|      |;`.  '     |;     `.     /' /'
\e[1;35m`.`.     |'  .   |    ||              /, |      |; `.       |;      )    /' /'
\e[0;35m `.`.    `.__^__/'   /, `.____.-.___,/,  |      |;  `.      |;     /    /' /'
\e[0;34m  `.`.             _/,   ,.-+- .  '      |      |;   `.     |;    /    /' /'
\e[1;34m   `.`.      _,.-'"    ,/        `+.     |      |;    `.___,'    /    /' /'
\e[1;36m    `.`.     `.      ,/             `.   `.____,'       """   ,.'    /' /'
\e[0;36m     `.`.     `.    ,|        ,,==._   "+-......__       _,.-"     ," /"
\e[0;32m      `.`.     `.   |        //    `."+__        '""""""'      _,+' ,"
\e[1;32m       `.`.    /',  '|       K       |.  '''--+...__   _,.=--'"  ,/'       _,.-=+"""""++-..
\e[1;33m        `.`.__/',^.  `.      "       |'            '""''      ,+'       ,+'         ,-.    `+.
\e[0;33m         `._'','   +. `.      `._,   /' .__    _.      _     <       ,+'   ,+-.     `. |     '`+.
\e[0;31m           ``'      `. `.          /',  `. """" |     (_)  ___`+._.+'      | /' ___  | |     _  '`+.
\e[1;31m                     `.   +-___-+"' ,^.  | c===-'_  _ ,-. / _ `+,-._    __ | |/'   `.| |__  (_)___.`'.
\e[1;35m                       `+.__  _...+'   | | ,--.|| |' )| || (_) || ,.`.,/  `| |(  C==<| '  `.,-.|  `+. +.
\e[0;35m                           '''       ,'  | |    | ./" | || ._,-;| || ||  ()  |>==u  )| ,^. || || D  ). `.
\e[0;34m                                   ,/   /__|.  ,|_|.  |_| `.__/,|_||_| `._/|_|.`._./'|_| |_||_|| ._/+   '.
\e[1;34m                                 ,'          +  _  ,-.   ,-.  ,--.   ,++-.-+. _                | |'     '.
\e[1;36m                                .|           I [_' | `+ / , ||_--.`.(  ()  ./(_) .---.         | |      /.
\e[0;36m                                +.           I ._] | . ` /| | ,--' | +___; | ,-./'   `+       ,|_|.    ,+
\e[0;32m                                `+                 | |`./ | ||  () |. __,+ | | ||  C==<               ,+
\e[1;32m                                 `|.              ,|_|.  ,|_|`.__/|_||___,/' |_|`+.__./             ,+
\e[1;33m                                    +.........._________________________________________________,.+'\e[m
```
- tmux Terminal-MUltipleXer

install [tmux](https://archlinux.org/packages/extra/x86_64/tmux/)
```sh
        pacman -Syu tmux
```
create System-Wide tmux Config-File 
```sh
        vim /etc/tmux.conf
```
```sh
set -g pane-border-status bottom
set -g pane-border-style fg=white
set -g pane-active-border-style fg=brightcyan
set -g pane-border-format ""
set -g status-style bg=black
set -g status-justify centre
set -g status-right "#[fg=brightblue]%I:%M %p "
set -g status-left " #[fg=brightblue]TMUX-#S"
set -g window-status-current-format "#[fg=brightmagenta]#{?window_zoomed_flag,( #I ),(#I)}"
set -g window-status-format "#[fg=magenta] #I "
set -g message-style bg=black,fg=white
set -g clock-mode-colour magenta
```
add Above-Contents to your `/etc/tmux.conf` file\
then
```lua
        tmux source-file /etc/tmux.conf
```
- use Mouse in console
```c
        systemctl enable gpm
        systemctl start gpm
```
- System-Wide ***profile*** configuration

open `/etc/profile` and change contents to
```bash
append_path() {
  case ":$PATH:" in
    *:"$1":*)
      ;;
    *)
      PATH="${PATH:+$PATH:}$1"
  esac
}

export PATH='/usr/local/sbin:/usr/local/bin:/usr/bin'

if [[ -d /etc/profile.d/ ]]; then
  for profile in /etc/profile.d/*.sh; do
    [[ -r $profile ]] && . "$profile"
  done
  unset profile
fi

[[ $- == *i* ]] && [[ -z $POSIXLY_CORRECT ]] && [[ ${0#-} != sh ]] && [[ -r /etc/bash.bashrc ]] && . /etc/bash.bashrc

unset -f append_path
unset TERMCAP
unset MANPATH
```

## .bash configuration and command alias
- enhance Bash-Tab-Completion
```sh
set show-all-if-unmodified on
set show-all-if-ambiguous on
set colored-stats on
set visible-stats on
set mark-symlinked-directories on
set colored-completion-prefix on
set menu-complete-display-prefix on
```
add Above-Contents to your `/etc/inputrc` file

- System-Wide bash configuration

ensure all User-Specific bash Config-File `~/.bashrc` have been removed\
then open `/etc/bash.bashrc` and Clear up all Default-Contents inside and Follow the configuration below
- make Command-Prompt awesome

open `/etc/bash.bashrc` file\
write `PS1` and `PS0` configuration to
```sh
PS1="\[\e[4C\e[0;36;40m__\e[1;35;44m \u \e[0;36;40m\]\n   |__> \[\e[1;36;40m\]"
PS0='\e[12C\e[1;32m|\\/|\n\e[12C\e[1;36m|  |\e[1;32;44m \h \e[1;34;40m\n\e[13C\\/\n\e[1;37m'
if [[ $EUID == 0 ]]
then
  PS1="\[\e[4C\e[0;31;40m__\e[0;31;43m \u \e[0;31;40m\]\n   |__> \[\e[1;33;40m\]"
  PS0='\e[12C\e[1;33m|\\/|\n\e[12C\e[1;31m|  |\e[1;32;43m \h \e[0;31;40m\n\e[13C\\/\n\e[1;37m'
else
  command clear
fi
```
then you can run `. /etc/bash.bashrc` to see the changes
- Interactive-Shell **Top-Bar**
```bash
tbar() {
  local tbar_mid=$((($COLUMNS - 6 >> 1)))
  local tbar_right=$((($COLUMNS - 9)))
  local tty_name=$(tty | sed 's#/dev/##')
  local bat_percent=$(cat /sys/class/power_supply/BAT0/capacity)
  local bat_format="\e[0;34;47m100% [II}"
  ((bat_percent < 100)) && bat_format=" \e[0;34;47m$bat_percent% [II\e[0;30;47m}"
  ((bat_percent < 64)) && bat_format=" \e[0;33;47m$bat_percent% [I\e[0;30;47mI}"
  ((bat_percent < 32)) && bat_format=" \e[0;31;47m$bat_percent% [\e[0;30;47mII}"
  echo -e "\n\e[1B\e[2A\e[s\e[0;0H\e[0;34;47m\e[K <$tty_name> [$(command pwd -LP)]\e[0;${tbar_mid}H$(date +"%I:%M %p")\e[0;${tbar_right}H$bat_format\e[u"
}

PROMPT_COMMAND=tbar
```
add Above-Contents to `/etc/bash.bashrc`\
and if you use `tmux` then append Contents-Below
```bash
if [[ -n $TMUX ]]; then
  PROMPT_COMMAND=''
  PS1="\[\e[2B\e[4C\e[0;36;40m__\e[1;35;44m \u \e[0;36;40m\]\n   |__> \[\e[s\e[0;0H\e[0;34;47m\e[K <\l> [\w]\e[u\e[1;36;40m\]"
  [[ $EUID == 0 ]] && PS1="\[\e[2B\e[4C\e[0;31;40m__\e[0;31;43m \u \e[0;31;40m\]\n   |__> \[\e[s\e[0;0H\e[0;34;47m\e[K <\l> [\w]\e[u\e[1;33;40m\]"
fi
```
then run `. /etc/bash.bashrc` to see the changes
## .other packages
- general command alias\
Below-Alias require [fzf](https://archlinux.org/packages/extra/x86_64/fzf/) be installed
```bash
alias ip='ip --color=auto'
alias grep='LC_ALL=C grep --color=auto'
alias sort='LC_ALL=C sort'
alias sed='LC_ALL=C sed'
alias awk='LC_ALL=C awk'
alias cut='LC_ALL=C cut'
alias uniq='LC_ALL=C uniq'
alias tr='LC_ALL=C tr'
alias comm='LC_ALL=C comm'
alias wc='LC_ALL=C wc'
alias diff='diff --color=auto'
alias mkdir='mkdir -v'
alias cp='cp -v'
alias mv='mv -v'
alias rm='rm -vf'
```
- pwd alias\
create a file `/usr/local/bin/alien_pwd` with content below
```bash
#!/usr/bin/bash

    color_mode=0

for arg in "$@"; do
    case "$arg" in
        --color=auto)
        ;;
        --color=always)
            (( $color_mode < 1 )) && color_mode=1
        ;;
        --color=never)
            color_mode=2
        ;;
        --help)
            command pwd --help
            exit
        ;;
        *)
            filtered_arg+=("$arg")
        ;;
    esac
done

case "${filtered_arg[@]}" in
    -P)
        if [[ $color_mode == 1 || -t 1 && $color_mode != 2 ]]; then
            command pwd -P | LC_ALL=C GREP_COLORS='ms=1;34' command grep -E --color=always '/|$'
        else
            command pwd -P
        fi
    ;;
    *)
        if [ -L "$PWD" ]; then
            if [[ $color_mode == 1 || -t 1 && $color_mode != 2 ]]; then
                command printf "$(command pwd) -> $(command pwd -P)" \
                    | LC_ALL=C GREP_COLORS='ms=1;34' command grep -E --color=always '/|$' \
                    | LC_ALL=C GREP_COLORS='ms=1;32' command grep -E --color=always ' -> |$'
            else
                command printf "$(command pwd) -> $(command pwd -P)"
            fi
        else
            if [[ $color_mode == 1 || -t 1 && $color_mode != 2 ]]; then
                command pwd | LC_ALL=C GREP_COLORS='ms=1;34' command grep -E --color=always '/|$'
            else
                command pwd
            fi
        fi
    ;;
esac
```
then append `/etc/bash.bashrc` with
```bash
alias pwd='alien_pwd'
```
- ls alias\
create a file `/usr/local/bin/alien_ls` with content below
```bash
#!/usr/bin/bash

    ls_color=0

for arg in "$@"; do
    case "$arg" in
        --color=auto)
        ;;
        --color=always)
            (( $ls_color < 1 )) && ls_color=1
        ;;
        --color=never)
            (( $ls_color < 2 )) && ls_color=2
        ;;
        -d | --directory | --)
            filtered_arg+=("$arg")
        ;;
        -*)
            ls_color=3
            break
        ;;
        *)
            filtered_arg+=("$arg")
        ;;
    esac
done

colorize() {
    LC_ALL=C GREP_COLORS='ms=1;35' command grep --color=always -E '([r-][w-][x-]){3}| [A-Z][a-z]{2} +[0-9]{1,2} |$' \
        | LC_ALL=C GREP_COLORS='ms=1;31' command grep --color=always -E '^b|\broot\b|$' \
        | LC_ALL=C GREP_COLORS='ms=1;34' command grep --color=always -E '^d|$' \
        | LC_ALL=C GREP_COLORS='ms=1;36' command grep --color=always -E '^l|$' \
        | LC_ALL=C GREP_COLORS='ms=1;33' command grep --color=always -E '^c|$' \
        | LC_ALL=C GREP_COLORS='ms=1;32' command grep --color=always -E '^-|^(total)|->|$'
}

case "$ls_color" in
    0)
        if [ -t 1 ]; then
            command ls --color=always -FAXhl "${filtered_arg[@]}" | colorize
        else
            command ls -FAXhl "$@"
        fi
    ;;
    1)
        command ls --color=always -FAXhl "${filtered_arg[@]}" | colorize
    ;;
    2)
        command ls -FAXhl "$@"
    ;;
    3)
        command ls "$@"
    ;;
esac

```
then append `/etc/bash.bashrc` with
```bash
alias ls='alien_ls'
```
- cd alias\
create a file `/usr/local/bin/alien_cd` with content below
```bash
#!/usr/bin/bash

    color_mode='--color=auto'

for arg in "$@"; do
    case "$arg" in
        --color=auto | --color=always | --color=never)
            color_mode="$arg"
        ;;
        --help)
            color_mode='help'
            break
        ;;
        *)
            filtered_arg+=("$arg")
        ;;
    esac
done

if [[ $color_mode == help ]]; then
    command cd --help
else
    command cd "${filtered_arg[@]}"
    command alien_ls "$color_mode" .
    command alien_pwd "$color_mode"
fi

    command unset filtered_arg color_mode
```
then append `/etc/bash.bashrc` with
```bash
alias cd='. /usr/local/bin/alien_cd'
```
- find alias\
the `find` alias requires [fzf](https://archlinux.org/packages/extra/x86_64/fzf/)
and [vim](https://archlinux.org/packages/extra/x86_64/vim/) be installed
\
create a file `/usr/local/bin/alien_find` with content below
```bash
#!/usr/bin/bash

if [ ! -t 1 ]; then
    command find "$@"
else
    for arg in "$@"; do 
        if [[ ! -e "$arg" && ! -e "${arg/%.all/}" ]]; then
            command find "$@"
            return
        elif [[ $arg == */.all ]]; then
            type_append=(/tmp/.fd_c /tmp/.fd_b /tmp/.fd_s /tmp/.fd_p)
            [ -e "$arg" ] && file_path+=("$arg") || file_path+=("${arg/%.all/}")
        else
            file_path+=("$arg")
        fi
    done
    file_name=$(
        {
            command mkfifo /tmp/.fd_d /tmp/.fd_l /tmp/.fd_f "${type_append[@]}"
            {
                command find "${file_path[@]}" -type d -print 2>/dev/null \
                    | LC_ALL=C GREP_COLORS='ms=1;34' command grep --color=always -E '/|$' >/tmp/.fd_d
            } &
            {
                command find "${file_path[@]}" -type l -print 2>/dev/null \
                    | LC_ALL=C GREP_COLORS='ms=1;36' command grep --color=always -E '/|$' >/tmp/.fd_l
            } &
            {
                command find "${file_path[@]}" -type f -print 2>/dev/null \
                    | LC_ALL=C GREP_COLORS='ms=1;32' command grep --color=always -E '/|$' >/tmp/.fd_f
            } &
            [[ $type_append == /tmp/.fd_c ]] && {
                {
                    command find "${file_path[@]}" -type c -print 2>/dev/null \
                        | LC_ALL=C GREP_COLORS='ms=1;33' command grep --color=always -E '/|$' >/tmp/.fd_c
                } &
                {
                    command find "${file_path[@]}" -type b -print 2>/dev/null \
                        | LC_ALL=C GREP_COLORS='ms=1;31' command grep --color=always -E '/|$' >/tmp/.fd_b
                } &
                {
                    command find "${file_path[@]}" -type s -print 2>/dev/null \
                        | LC_ALL=C GREP_COLORS='ms=1;35' command grep --color=always -E '/|$' >/tmp/.fd_s
                } &
                {
                    command find "${file_path[@]}" -type p -print 2>/dev/null \
                        | LC_ALL=C GREP_COLORS='ms=1;37' command grep --color=always -E '/|$' >/tmp/.fd_p
                } &
            } &
            command cat "${type_append[@]}" /tmp/.fd_d /tmp/.fd_l /tmp/.fd_f
            command rm -f "${type_append[@]}" /tmp/.fd_d /tmp/.fd_l /tmp/.fd_f
        } \
            | command fzf \
                --ansi -e --cycle --color=base16 --scheme=path \
                --info=inline-right --input-border=sharp \
                --layout=reverse-list --gutter='|' --pointer='[>' \
                --preview='
                    case "$(command file -b -L -i {})" in
                        */directory*)
                            command alien_ls --color=always {}
                        ;;
                        *image/*)
                            command file -b {}
                            command chafa --format=symbols --symbols=latin --fill=stipple --colors=16 --dither=diffusion --dither-grain=2x2 --dither-intensity=inf --work=9 {}
                        ;;
                        *video/*)
                            command file -b {}
                            command ffmpeg -loglevel quiet -nostats -hide_banner -i {} -vf select="eq(n\,128)" -vframes 1 -f image2pipe -vcodec mjpeg - \
                                | command chafa --format=symbols --symbols=latin --fill=stipple --colors=16 --dither=diffusion --dither-grain=2x2 --dither-intensity=inf --work=9 -
                        ;;
                        */zstd*)
                            command file -b {}
                            command tar -tf {} >/dev/null 2>&1 && \
                                command tar -tf {} \
                            || \
                            command modinfo {} >/dev/null 2>&1 && \
                                command modinfo {} \
                            || \
                                command zstdcat {}
                        ;;
                        */gzip*)
                            command file -b {}
                            command tar -tf {} >/dev/null 2>&1 && \
                                command tar -tf {} \
                            || \
                            command modinfo {} >/dev/null 2>&1 && \
                                command modinfo {} \
                            || \
                                command zcat {}
                        ;;
                        */x-xz*)
                            command file -b {}
                            command tar -tf {} >/dev/null 2>&1 && \
                                command tar -tf {} \
                            || \
                            command modinfo {} >/dev/null 2>&1 && \
                                command modinfo {} \
                            || \
                                command xzcat {}
                        ;;
                        */x-bzip2*)
                            command file -b {}
                            command tar -tf {} >/dev/bull 2>&1 && command tar -tf {} || command bzcat {}
                        ;;
                        *=binary* | *cannot*)
                            command file -b {}
                        ;;
                        *)
                            command file -b {}
                            command alien_cat -n --color=always {}
                        ;;
                    esac
                ' \
                --preview-border=sharp --preview-window='up,60%,<16(hidden)'
    )
    if [ -n "$file_name" ]; then
        case "$(command file -b -L -i "$file_name")" in
            */directory*)
                . /usr/local/bin/alien_cd "$file_name"
                command unset type_append file_path file_name
                . /usr/local/bin/alien_find .
            ;;
            *image/* | *video/* | *audio/*)
                command mpv \
                    --scale=ewa_lanczos \
                    --cscale=ewa_lanczos \
                    --dscale=mitchell \
                    --tscale=oversample \
                    --scale-antiring=1.0 \
                    --cscale-antiring=1.0 \
                    --sigmoid-upscaling=yes \
                    --interpolation=yes \
                    --audio-normalize-downmix=yes \
                    --audio-format=float \
                    --volume-max=100 "$file_name"
            ;;
            *=binary* | *cannot*)
                command alien_file "$file_name"
            ;;
            *)
                command vim "$file_name"
            ;;
        esac
    fi
    command unset type_append file_path file_name
fi
```
then append `/etc/bash.bashrc` with
```bash
alias find='. /usr/local/bin/alien_find'
```
- lsblk alias\
create a file `/usr/local/bin/alien_lsblk` with content below
```bash
#!/usr/bin/bash

    color_format=0
    color_control=0

for arg in "$@"; do
    case "$arg" in
        --color=auto)
        ;;
        --color=always)
            (( $color_control < 1 )) && color_control=1
        ;;
        --color=never)
            color_control=2
        ;;
        -*J* | --json)
            (( $color_format < 1 )) && color_format=1
            filtered_arg+=("$arg")
        ;;
        -*H* | --list-columns)
            (( $color_format < 2 )) && color_format=2
        ;;
        --highlight* | -*V* | --version)
            (( $color_format < 3 )) && color_format=3
            filtered_arg+=("$arg")
        ;;
        -*h* | --help)
            color_format=4
        ;;
        *)
            filtered_arg+=("$arg")
        ;;
    esac
done

    lsblk_columns=(
        -e '\bNAME\b'
        -e '\bALIGNMENT\b'
        -e '\bID-LINK\b'
        -e '\bID\b'
        -e '\bDISC-ALN\b'
        -e '\bDAX\b'
        -e '\bDISC-GRAN\b'
        -e '\bDISK-SEQ\b'
        -e '\bDISC-MAX\b'
        -e '\bDISC-ZERO\b'
        -e '\bFSAVAIL\b'
        -e '\bFSROOTS\b'
        -e '\bFSSIZE\b'
        -e '\bFSTYPE\b'
        -e '\bFSUSED\b'
        -e '\bFSUSE\b%'
        -e '\bFSVER\b'
        -e '\bGROUP\b'
        -e '\bHCTL\b'
        -e '\bHOTPLUG\b'
        -e '\bKNAME\b'
        -e '\bLABEL\b'
        -e '\bLOG-SEC\b'
        -e '\bMAJ:MIN\b'
        -e '\bMAJ\b'
        -e '\bMIN\b'
        -e '\bMIN-IO\b'
        -e '\bMODE\b'
        -e '\bMODEL\b'
        -e '\bMQ\b'
        -e '\bOPT-IO\b'
        -e '\bOWNER\b'
        -e '\bPARTFLAGS\b'
        -e '\bPARTLABEL\b'
        -e '\bPARTN\b'
        -e '\bPARTTYPE\b'
        -e '\bPARTTYPENAME\b'
        -e '\bPARTUUID\b'
        -e '\bPATH\b'
        -e '\bPHY-SEC\b'
        -e '\bPKNAME\b'
        -e '\bPTTYPE\b'
        -e '\bPTUUID\b'
        -e '\bRA\b'
        -e '\bRAND\b'
        -e '\bREV\b'
        -e '\bRM\b'
        -e '\bRO\b'
        -e '\bROTA\b'
        -e '\bRQ-SIZE\b'
        -e '\bSCHED\b'
        -e '\bSERIAL\b'
        -e '\bSIZE\b'
        -e '\bSTART\b'
        -e '\bSTATE\b'
        -e '\bSUBSYSTEMS\b'
        -e '\bMOUNTPOINT\b'
        -e '\bMOUNTPOINTS\b'
        -e '\bTRAN\b'
        -e '\bTYPE\b'
        -e '\bUUID\b'
        -e '\bVENDOR\b'
        -e '\bWSAME\b'
        -e '\bWWN\b'
        -e '\bZONED\b'
        -e '\bZONE-SZ\b'
        -e '\bZONE-WGRAN\b'
        -e '\bZONE-APP\b'
        -e '\bZONE-NR\b'
        -e '\bZONE-OMAX\b'
        -e '\bZONE-AMAX\b'
        -e '$'
    )

case "$color_format" in
    0)
        if [[ $color_control == 1 || -t 1 && $color_control != 2 ]]; then
            command lsblk "${filtered_arg[@]}" \
                | LC_ALL=C GREP_COLORS='ms=1;32' command grep -E --color=always '/| [0-9]+:[0-9]+ | [0-9]+\.?[0-9]*[BKMGTPEZY] |$' \
                | LC_ALL=C GREP_COLORS='ms=1;34' command grep -E --color=always '`-|\|-|└|├|─| part |([r-][w-][x-]){3}|$' \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep -E --color=always "${lsblk_columns[@]}" \
                | LC_ALL=C GREP_COLORS='ms=1;36' command grep -E --color=always ' disk | none | [0-9]+% |$' \
                | LC_ALL=C GREP_COLORS='ms=1;33' command grep -E --color=always '\[SWAP\]| ([[:xdigit:]]+-)+[[:xdigit:]]+ |$'
        else
            command lsblk "${filtered_arg[@]}"
        fi
    ;;
    1)
        if [[ $color_control == 1 || -t 1 && $color_control != 2 ]]; then
            command lsblk "${filtered_arg[@]}" \
                | LC_ALL=C GREP_COLORS='ms=1;32' command grep -E --color=always '[0-9]+\.?[0-9]*[BKMGTPEZY]|[0-9]+[:.][0-9]+|[0-9]+%|([[:xdigit:]]+-)+[[:xdigit:]]+|$' \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep -Ei --color=always "${lsblk_columns[@]}" \
                | LC_ALL=C GREP_COLORS='ms=1;31' command grep -E --color=always '["{}]|$' \
                | LC_ALL=C GREP_COLORS='ms=1;34' command grep -E --color=always '[:,]|$'
        else
            command lsblk "${filtered_arg[@]}"
        fi
    ;;
    2)
        if [[ $color_control == 1 || -t 1 && $color_control != 2 ]]; then
            command lsblk -H \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep -E --color=always "${lsblk_columns[@]}" \
                | LC_ALL=C GREP_COLORS='ms=1;36' command grep -E --color=always ' <[a-z]+\|?[a-z]+> |$'
        else
            command lsblk -H
        fi
    ;;
    3)
        command lsblk "${filtered_arg[@]}"
    ;;
    4)
        if [[ $color_control == 1 || -t 1 && $color_control != 2 ]]; then
            LC_ALL=C
            command lsblk -h \
                | LC_ALL=C GREP_COLORS='ms=1;32' command grep -E --color=always -- '-[[:alpha:]],|$' \
                | LC_ALL=C GREP_COLORS='ms=1;36' command grep -E --color=always ' --[a-z]+-?[a-z]+ ?(<[a-z]+>)?(\[([[:punct:]]+[a-z]+)+[[:punct:]]+\])?|$'
        else
            command lsblk -h
        fi
    ;;
esac
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_lsblk'
```
- findmnt alias\
create a file `/usr/local/bin/alien_findmnt` with content below
```bash
#!/usr/bin/bash

    color_format=0
    color_control=0

for arg in "$@"; do
    case "$arg" in
        --color=auto)
        ;;
        --color=always)
            (( $color_control < 1 )) && color_control=1
        ;;
        --color=never)
            color_control=2
        ;;
        -*J* | --json)
            (( $color_format < 1 )) && color_format=1
            filtered_arg+=("$arg")
        ;;
        -*H* | --list-columns)
            (( $color_format < 2 )) && color_format=2
        ;;
        -*V* | --version)
            (( $color_format < 3 )) && color_format=3
        ;;
        -*h* | --help)
            color_format=4
        ;;
        *)
            filtered_arg+=("$arg")
        ;;
    esac
done

    findmnt_columns=(
        -e '\bTARGET\b'
        -e '\bACTION\b'
        -e '\bAVAIL\b'
        -e '\bFREQ\b'
        -e '\bFSROOT\b'
        -e '\bFSTYPE\b'
        -e '\bFS-OPTIONS\b'
        -e '\bID\b'
        -e '\bINO.AVAIL\b'
        -e '\bINO.TOTAL\b'
        -e '\bINO.USED\b'
        -e '\bINO.USE\b%'
        -e '\bLABEL\b'
        -e '\bMAJ:MIN\b'
        -e '\bOLD-OPTIONS\b'
        -e '\bOLD-TARGET\b'
        -e '\bOPTIONS\b'
        -e '\bOPT-FIELDS\b'
        -e '\bPARENT\b'
        -e '\bPARTLABEL\b'
        -e '\bPARTUUID\b'
        -e '\bPASSNO\b'
        -e '\bPROPAGATION\b'
        -e '\bSIZE\b'
        -e '\bSOURCE\b'
        -e '\bSOURCES\b'
        -e '\bTID\b'
        -e '\bUNIQ-ID\b'
        -e '\bUSED\b'
        -e '\bUSE\b%'
        -e '\bUUID\b'
        -e '\bVFS-OPTIONS\b'
        -e '$'
    )

case "$color_format" in
    0)
        if [[ $color_control == 1 || -t 1 && $color_control != 2 ]]; then
            command findmnt "${filtered_arg[@]}" \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep -E --color=always "${findmnt_columns[@]}" \
                | LC_ALL=C GREP_COLORS='ms=1;36' command grep -E --color=always '\||\|-|`-|│|└|├|─|$' \
                | LC_ALL=C GREP_COLORS='ms=1;34' command grep -E --color=always '/|,|=|$' \
                | LC_ALL=C GREP_COLORS='ms=1;33' command grep -E --color=always '[0-9]+.?[0-9]*[BKMGTPEZY]|$' \
                | LC_ALL=C GREP_COLORS='ms=1;31' command grep -E --color=always '[0-9]+%|$'
        else
            command findmnt "${filtered_arg[@]}"
        fi
    ;;
    1)
        if [[ $color_control == 1 || -t 1 && $color_control != 2 ]]; then
            command findmnt "${filtered_arg[@]}" \
                | LC_ALL=C GREP_COLORS='ms=1;33' command grep -E --color=always '[:{},/=]|$' \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep -Ei --color=always -e '"' "${findmnt_columns[@]}"
        else
            command findmnt "${filtered_arg[@]}"
        fi
    ;;
    2)
        if [[ $color_control == 1 || -t 1 && $color_control != 2 ]]; then
            command findmnt -H \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep -E --color=always "${findmnt_columns[@]}" \
                | LC_ALL=C GREP_COLORS='ms=1;36' command grep -E --color=always ' <[a-z\|]+> |$'
        else
            command findmnt -H
        fi
    ;;
    3)
        command findmnt -V
    ;;
    4)
        if [[ $color_control == 1 || -t 1 && $color_control != 2 ]]; then
            command findmnt -h \
                | LC_ALL=C GREP_COLORS='ms=1;36' command grep -E --color=always '\[|\]|\||$' \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep -E --color=always '[A-Z][a-z ]+:|$' \
                | LC_ALL=C GREP_COLORS='ms=1;32' command grep -E --color=always -- '-[A-Za-z],|<[a-z]+>|$' \
                | LC_ALL=C GREP_COLORS='ms=1;34' command grep -E --color=always -- '--[a-z]+-?[a-z]+|$'
        else
            command findmnt -h
        fi
    ;;
esac
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_findmnt'
```
- mount alias\
create a file `/usr/local/bin/alien_mount` with content below
```bash
#!/usr/bin/bash

    mount_style=0
    color_control='--color=auto'

if (( $# > 0 )); then
        lbmnt=0

    for arg in "$@"; do
        if [ -b "$arg" ]; then
            (( $mount_style < 1 )) && mount_style=1
            filtered_arg+=("$arg")
        else
            case "$arg" in
                -l* | --show-labels)
                    lbmnt=1
                    filtered_arg+=("$arg")
                ;;
                --make-*)
                    (( $mount_style < 2 )) && mount_style=2
                    filtered_arg+=("$arg")
                ;;
                -*V* | --version)
                    (( $mount_style < 3 )) && mount_style=3
                ;;
                -*h* | --help)
                    mount_style=4
                ;;
                --color=auto)
                ;;
                --color=always)
                    [[ $color_control != --color=never ]] && color_control='--color=always'
                ;;
                --color=never)
                    color_control='--color=never'
                ;;
                *)
                    filtered_arg+=("$arg")
                ;;
            esac
        fi
    done

        (( $lbmnt == 0 && $mount_style == 0 )) && mount_style=2
fi

case "$mount_style" in
    0)
        if [[ $color_control == --color=always || -t 1 && $color_control != --color=never ]]; then
            command mount -v "${filtered_arg[@]}" \
                | LC_ALL=C GREP_COLORS='ms=1;32' command grep -E --color=always ' on |$' \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep -E --color=always ' type |$' \
                | LC_ALL=C GREP_COLORS='ms=1;36' command grep -E --color=always '/|$' \
                | LC_ALL=C GREP_COLORS='ms=1;34' command grep -E --color=always ' \(.+\)|$'
        else
            command mount -v "${filtered_arg[@]}"
        fi
    ;;
    1)
        command mount -v "${filtered_arg[@]}" && command alien_lsblk "$color_control"
    ;;
    2)
        command mount -v "${filtered_arg[@]}" && command alien_findmnt "$color_control" -D --tree
    ;;
    3)
        command mount -V
    ;;
    4)
        if [[ $color_control == --color=always || -t 1 && $color_control != --color=never ]]; then
            command mount -h \
                | LC_ALL=C GREP_COLORS='ms=1;31' command grep -E --color=always '\[|\]|$' \
                | LC_ALL=C GREP_COLORS='ms=1;33' command grep -E --color=always '<[a-z]+>|$' \
                | LC_ALL=C GREP_COLORS='ms=1;32' command grep -E --color=always '\-[a-zA-Z],|$' \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep -E --color=always '[A-Z][a-z]+:|$' \
                | LC_ALL=C GREP_COLORS='ms=1;36' command grep -E --color=always '\--[a-z]+-?[a-z]+|$' \
                | LC_ALL=C GREP_COLORS='ms=1;34' command grep -E --color=always '[A-Z]+=|$'
        else
            command mount -h
        fi
    ;;
esac
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_mount'
```
- umount alias\
create a file `/usr/local/bin/alien_umount` with content below
```bash
#!/usr/bin/bash

    umount_mode=0
    color_control='--color=auto'

for arg in "$@"; do
    if [ -b "$arg" ]; then
        (( $umount_mode < 1 )) && umount_mode=1
        filtered_arg+=("$arg")
    else
        case "$arg" in
            -*q* | --quiet)
                (( $umount_mode < 2 )) && umount_mode=2
                filtered_arg+=("$arg")
            ;;
            -*V* | --version)
                (( $umount_mode < 3 )) && umount_mode=3
            ;;
            -*h* | --help)
                umount_mode=4
            ;;
            --color=auto)
            ;;
            --color=always)
                [[ $color_control != --color=never ]] && color_control='--color=always'
            ;;
            --color=never)
                color_control='never'
            ;;
            *)
                filtered_arg+=("$arg")
            ;;
        esac
    fi
done

case "$umount_mode" in
    0)
        command umount -v "${filtered_arg[@]}" && command alien_findmnt "$color_control" -D --tree
    ;;
    1)
        command umount -v "${filtered_arg[@]}" && command alien_lsblk "$color_control"
    ;;
    2)
        command umount "${filtered_arg[@]}"
    ;;
    3)
        command umount -V
    ;;
    4)
        if [[ $color_control == --color=always || -t 1 && $arg != --color=never ]]; then
            command umount -h \
                | LC_ALL=C GREP_COLORS='ms=1;32' command grep -E --color=always '\-[a-zA-Z],|$' \
                | LC_ALL=C GREP_COLORS='ms=1;36' command grep -E --color=always '\--[a-z]+-?[a-z]+|$'
        else
            command umount -h
        fi
    ;;
esac
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_umount'
```
- lspci alias\
create a file `/usr/local/bin/alien_lspci` with content below
```bash
#!/usr/bin/bash

    mode=0

for arg in "$@"; do
    case "$arg" in
        --color=auto)
        ;;
        --color=always)
            color=always
        ;;
        --color=never)
            color=never
        ;;
        -*xxx*|-*M*|-*Q*|-*F*|-*A*|-*G*|-*O*|-*H*)
            mode=2
            filtered_arg+=("$arg")
        ;;
        *)
            (( $mode < 1 )) && mode=1
            filtered_arg+=("$arg")
        ;;
    esac
done

colorize() {
    LC_ALL=C GREP_COLORS='ms=1;36' command grep -E --color=always '\b[[:xdigit:]]+[.:][[:xdigit:]]+\b|$' \
        | LC_ALL=C GREP_COLORS='ms=1;33' command grep -E --color=always -- '-\[|\]-+|\+-|\\-|\||$' \
        | LC_ALL=C GREP_COLORS='ms=1;31' command grep -E --color=always ',|$'
}

case "$mode" in
    0)
        if [[ -t 1 || $color == always && $color != never ]]; then
            command lspci -b -k -t -x -vvv -pp -nn -qq | colorize
        else
            command lspci -b -k -t -x -vvv -pp -nn -qq
        fi
    ;;
    1)
        if [[ -t 1 || $color == always && $color != never ]]; then
            command lspci "${filtered_arg[@]}" | colorize
        else
            command lspci "${filtered_arg[@]}"
        fi
    ;;
    2)
        command lspci "${filtered_arg[@]}"
    ;;
esac
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_lspci'
```
- cat alias\
create a file `/usr/local/bin/alien_cat` with content below
```bash
#!/usr/bin/bash

    mode=0
    color_require=0

for arg in "$@"; do
    case "$arg" in
        --color=auto)
        ;;
        --color=always)
            (( $color_require < 1 )) && color_require=1
        ;;
        --color=never)
            color_require=2
        ;;
        --version)
            (( $mode < 1 )) && mode=1
        ;;
        --help)
            mode=2
        ;;
        -n | --number)
            line_number='^ +[0-9]+'
            filtered_arg+=("$arg")
        ;;
        *)
            filtered_arg+=("$arg")
        ;;
    esac
done

colorize() {
    LC_ALL=C GREP_COLORS='ms=1;34' command grep -E --color=always "${line_number}|;|\[|\]|__[a-zA-Z0-9_.@]+__|(::)?[_a-zA-Z]+[0-9.a-z@A-Z_]*:[:0-9.a-z@A-Z_]*|$" \
        | LC_ALL=C GREP_COLORS='ms=1;33' command grep -E --color=always '0b([01]|_)+|[0-9]+[.0-9]*\$|$' \
        | LC_ALL=C GREP_COLORS='ms=1;32' command grep -E --color=always '0[xX]([[:xdigit:]]|_*|\.*)+|$' \
        | LC_ALL=C GREP_COLORS='ms=1;31' command grep -E --color=always '\+|-|\*|/|%|=|<|>|!|&|\||\^|~|$' \
        | LC_ALL=C GREP_COLORS='ms=1;35' command grep -E --color=always '\bif\b|\bthen\b|\belse\b|\belif\b|\bfi\b|\bendif\b|\bfor\b|\bbreak\b|\bwhile\b|\bdo\b|\bdone\b|\bcase\b|\bin\b|\besac\b|\bfn\b|\bfunc\b|\bfunct\b|\bfunction\b|$' \
        | LC_ALL=C GREP_COLORS='ms=1;36' command grep -E --color=always '\(|\)|\{|\}|"|`|#|\\|,|$'
}

case "$mode" in
    0)
        if [[ $color_require == 1 || -t 1 && $color_require != 2 ]]; then
            LC_ALL=C command cat "${filtered_arg[@]}" | colorize
        else
            LC_ALL=C command cat "${filtered_arg[@]}"
        fi
    ;;
    1)
        LC_ALL=C command cat --version
    ;;
    2)
        if [[ $color_require == 1 || -t 1 && $color_require != 2 ]]; then
            command cat --help \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep -E --color=always '\-[a-zA-Z],|$' \
                | LC_ALL=C GREP_COLORS='ms=1;36' command grep -E --color=always '\--[a-zA-Z]+(-[a-zA-Z]+)*|$'
        else
            command cat --help
        fi
    ;;
esac
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_cat'
```
- sha256sum alias\
create a file `/usr/local/bin/alien_sha256sum` with content below
```bash
#!/usr/bin/bash

    mode=0

for arg in "$@"; do
    case "$arg" in
        --color=auto | -t | --text)
        ;;
        --color=always)
            [[ $color != never ]] && color=always
        ;;
        --color=never)
            color=never
        ;;
        -b | --binary|--)
            filtered_arg+=("$arg")
        ;;
        --tag)
            (( $mode < 1 )) && mode=1
            filtered_arg+=("$arg")
        ;;
        -*)
            mode=2
            filtered_arg+=("$arg")
        ;;
        *)
            filtered_arg+=("$arg")
        ;;
    esac
done

case "$mode" in
    0)
        if [[ -t 1 || $color == always && $color != never ]]; then
            LC_ALL=C command awk '{print " \033[0;92;100m" $1 " \033[0;96;100m" $2 "\033[0m"}' <(command sha256sum "${filtered_arg[@]}")
        else
            command sha256sum "${filtered_arg[@]}"
        fi
    ;;
    1)
        if [[ -t 1 || $color == always && $color != never ]]; then
            LC_ALL=C command awk '{print " \033[0;94;100m" $1 " \033[0;96;100m" $2 " \033[0;91;100m" $3 " \033[0;92;100m" $4 "\033[0m"}' <(command sha256sum "${filtered_arg[@]}")
        else
            command sha256sum "${filtered_arg[@]}"
        fi
    ;;
    2)
        command sha256sum "${filtered_arg[@]}"
    ;;
esac
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_sha256sum'
```
- file alias\
create a file `/usr/local/bin/alien_file` with content below
```bash
#!/usr/bin/bash

    mode=0
    color=0

for arg in "$@"; do
    case "$arg" in
        -*F | --separator | -b | --brief | -S | --no-sandbox | -C | --compile | -d | --debug | -v | --version)
            (( $mode < 1 )) && mode=1
        ;;
        --color=auto)
        ;;
        --color=always)
            (( $color < 1 )) && color=1
        ;;
        --color=never)
            color=2
        ;;
        --help)
            mode=2
        ;;
        *)
            filtered_arg+=("$arg")
        ;;
    esac
done

case "$mode" in
    0)
        if [[ $color == 1 || -t 1 && $color != 2 ]]; then
            command file -F ' > <' "${filtered_arg[@]}" \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep --color=always -E '^.+>|$' \
                | LC_ALL=C GREP_COLORS='ms=1;33' command grep --color=always -E ' <.+|$'
        else
            command file -F ' > <' "${filtered_arg[@]}"
        fi
    ;;
    1)
        command file "$@"
    ;;
    2)
        if [[ $color == 1 || -t 1 && $color != 2 ]]; then
            command file --help \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep --color=always -E -- '-[a-zA-Z0],|$' \
                | LC_ALL=C GREP_COLORS='ms=1;33' command grep --color=always -E -- '--[0a-z-]+|$'
        else
            command file --help
        fi
    ;;
esac
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_file'
```
- ps alias\
create a file `/usr/local/bin/alien_ps` with content below
```bash
#!/usr/bin/bash

if [ ! -t 1 ]; then
    command ps "$@"
elif (( $# ==  0 )); then
    command ps -A u --sort=-%mem,-%cpu | fzf \
        --header-lines=1 --header-lines-border=sharp \
        --cycle -e -m --ansi --color=base16 --layout=reverse-list --gutter='|' --pointer='[>' \
        --info=inline-right --input-border=sharp \
        --preview='command free -hlwtv' \
        --preview-border=none \
        --preview-window='up:7,noinfo,<7(hidden)'
else
    mode=0
    for arg in "$@"; do
        case "$arg" in
            *f*)
                if [[ "$arg" != -*f* ]] && [[ "$arg" != --forest ]]; then
                    mode=1
                fi
            ;;
            -V | V | --version | --help)
                mode=1
            ;;
        esac
    done
    if (( $mode == 0 )); then
        command ps "$@" | fzf \
            --header-lines=1 --header-lines-border=sharp \
            --cycle -e -m --ansi --color=base16 --layout=reverse-list --gutter='|' --pointer='[>' \
            --info=inline-right --input-border=sharp \
            --preview='command free -hlwtv' \
            --preview-border=none \
            --preview-window='up:7,noinfo,<7(hidden)'
    else
        command ps "$@"
    fi
fi
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_ps'
```
- kill alias\
create a file `/usr/local/bin/alien_kill` with content below
```bash
#!/usr/bin/bash

case "$#" in
    0)
        mode=1
    ;;
    1)
        case "$1" in
        --help)
            mode=0
        ;;
        -l | -L)
            mode=2
        ;;
        -*)
            mode=1
        ;;
        *)
            mode=0
        ;;
        esac
    ;;
    2)
        if [[ $1 == -n || $1 == -s ]]; then
            mode=1
        else
            mode=0
        fi
    ;;
    *)
        mode=0
    ;;
esac

case "$mode" in
    0)
        command kill "$@"
    ;;
    1)
        process_identifier=$(
            command ps -A u --sort=-%mem,-%cpu \
                | fzf \
                    --header-lines=1 --header-lines-border=sharp \
                    --cycle -e -m --ansi --color=base16 --layout=reverse-list --gutter='|' --pointer='[>' \
                    --info=inline-right --input-border=sharp \
                    --preview='command free -hlwtv' \
                    --preview-border=none \
                    --preview-window='up:7,noinfo,<7(hidden)' \
                | command awk '{print $2}'
        )
        [[ -n $process_identifier ]] && command kill "$@" "$process_identifier"
    ;;
    2)
        if [ -t 1 ]; then
            command kill -l \
                | LC_ALL=C GREP_COLORS='ms=1;35' command grep --color=always -E '[0-9]+\)|$' \
                | LC_ALL=C GREP_COLORS='ms=1;33' command grep --color=always -E 'SIG|$'
        else
            command kill -l
        fi
    ;;
esac
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_kill'
```
- free alias\
create a file `/usr/local/bin/alien_free` with content below
```bash
#!/usr/bin/bash
(( $# < 1 )) && free -hlwtv || free "$@"
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_free'
```
- history alias\
create a file `/usr/local/bin/alien_free` with content below
```bash
#!/usr/bin/bash

if (( $# == 0 )); then
    hcmd=$(
        command history \
            | LC_ALL=C command grep --color=always -E ' [0-9]+ |$' \
            | command fzf \
                --ansi -e --cycle --color=base16 --scheme=history \
                --info=inline-right --input-border=sharp \
                --tac --gutter='|' --pointer='[>' --list-border=sharp \
            | command awk '{$1=""}1' 
    )
    [ -n "$hcmd" ] && command eval "$hcmd"
else
    command history "$@"
fi
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='. /usr/local/bin/alien_history'
```

- fzf

install [fzf]()
```py
        pacman -Syu fzf
```
fzf alias\
create a file `/usr/local/bin/alien_fzf` with content below
```bash
#!/usr/bin/bash

if [[ -z "$FZF_DEFAULT_OPTS" && -z "$FZF_DEFAULT_OPTS_FILE" ]]; then
        options=(
            --ansi
            --color=base16
            --info=inline-right
            --input-border=sharp
            --layout=reverse-list
            --multi
            --cycle
            --gutter='|'
            --gutter-raw='|'
            --pointer='[>'
            --list-border=sharp
        )
        style='default'
        style_lock=0

    for arg in "$@"; do
        case "$arg" in
            --ansi|-m|--multi|--cycle)
            ;;
            --color=*)
                options[1]="$arg"
            ;;
            --info=*)
                options[2]="$arg"
            ;;
            --input-border=*)
                options[3]="$arg"
            ;;
            --layout=*)
                options[4]="$arg"
            ;;
            --gutter=*)
                options[7]="$arg"
            ;;
            --gutter-raw=*)
                options[8]="$arg"
            ;;
            --pointer=*)
                options[9]="$arg"
            ;;
            --list-border=*)
                options[10]="$arg"
            ;;
            --no-logo)
                (( $style_lock == 0 )) && style="$arg"
            ;;
            --version)
                if (( $style_lock < 1 )); then
                    style_lock=1
                    style="$arg"
                fi
            ;;
            -h | --help)
                if (( $style_lock < 2 )); then
                    style_lock=2
                    style="$arg"
                fi
            ;;
            --man)
                if (( $style_lock < 3 )); then
                    style="$arg"
                    break
                fi
            ;;
            --preview*)
                style='--no-logo'
                extended_options+=("$arg")
            ;;
            *)
                extended_options+=("$arg")
            ;;
        esac
    done
else
    style=system
fi

case "$style" in
    default)
        fzf_logo="\
   \e[1;32;40m          _._     \e[1;37;40m  _._
   \e[1;32;40m         j7~*^    \e[1;37;40m j7~*^
   \e[1;31;40m zx   \e[1;32;40m  a0bo aod/ \e[1;37;40ma0bo
   \e[1;31;40m \\\`*b.\e[1;32;40m    M\\\"  \\\`Z7\e[1;37;40m   M\\\"
   \e[1;31;40m j7/  \e[1;32;40m  ,N'  /7   \e[1;37;40m,N'
   \e[1;31;40m \\\`'  \e[1;32;40m   ;U  /Ebad\e[1;37;40m ;U
 \e[0;30;47m command-line FuZzy Finder \e[m"
        command fzf "${options[@]}" "${extended_options[@]}" \
            --preview="command printf \"$fzf_logo\""\
            --preview-window='up:7,noinfo,<7(hidden)' \
            --preview-border=none
    ;;
    --no-logo)
        command fzf "${options[@]}" "${extended_options[@]}"
    ;;
    --version)
        command echo -e "\
   \e[1;32;40m          _._     \e[1;37;40m  _._
   \e[1;32;40m         j7~*^    \e[1;37;40m j7~*^
   \e[1;31;40m zx   \e[1;32;40m  a0bo aod/ \e[1;37;40ma0bo
   \e[1;31;40m \`*b.\e[1;32;40m    M\"  \`Z7\e[1;37;40m   M\"
   \e[1;31;40m j7/  \e[1;32;40m  ,N'  /7   \e[1;37;40m,N'
   \e[1;31;40m \`'  \e[1;32;40m   ;U  /Ebad\e[1;37;40m ;U
 \e[0;30;47m command-line FuZzy Finder \e[m"
        command fzf --version
    ;;
    -h | --help)
        command fzf --help \
            | LC_ALL=C GREP_COLORS='ms=1;35' command grep --color=always -E '\b[A-Z]+\b|$' \
            | LC_ALL=C GREP_COLORS='ms=1;36' command grep --color=always -E '\--[a-z]+(-[a-z]+)*|$' \
            | command alien_fzf --no-input
    ;;
    --man)
        command fzf --man | command alien_cat -n --color=always | command alien_fzf --no-logo
    ;;
    system)
        command fzf "$@"
    ;;
esac
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_fzf'
```

- fastfetch

install [fastfetch](https://archlinux.org/packages/extra/x86_64/fastfetch/)
```py
        pacman -Syu fastfetch
```
and Create file `~/.config/fastfetch/logo`\
then Draw /\\rch Cutie-Mark out ( i means Arch-Logo )
```lua
                  .
                 / \
                /   \
               /     \
              /       \
             />,       \
            /  `*.      \
           /      `      \
          /               \
         /                 \
$2        /      ,.-+-..      \
       /      ,/'   `\.      \
      /      .|'     `|.   _  \
     /       :|.     ,|;    `+.\
    /        .\:     ;/,      "<\
   /     __,--+"     "+--.__     \
  /  _,+'"                 "'+._  \
 /,-'                           `-.\
'                                   '
```
generate Config-File to `~/.config/fastfetch/config.jsonc`
```py
        fastfetch --gen-config
```
now Change the `config.jsonc` file contents to
```jsonc
{
  "logo": {"source": "~/.config/fastfetch/logo"},
  "display": {
    "color": {"separator": "yellow", "output": "cyan"},
    "separator": " | "
  },
  "modules": [
    {"type": "kernel", "key": " /\\rch Linux", "keyColor": "blue"},
    {"type": "custom", "format": ">-----------<+>----------------------------------<", "outputColor": "separator"},
    {"type": "uptime", "key": "   Uptime   ", "keyColor": "green"},
    {"type": "shell", "key": "   Shell    ", "keyColor": "green"},
    {"type": "terminal", "key": "   Terminal ", "keyColor": "green"},
    {"type": "terminalfont", "key": "   Font     ", "keyColor": "green"},
    {"type": "packages", "key": "   Packages ", "keyColor": "green"},
    {"type": "localip", "key": "   Local IP ", "keyColor": "green"},
    {"type": "custom", "format": ">-----------<+>----------------------------------<", "outputColor": "separator"},
    {"type": "display", "key": "   Display  ", "keyColor": "magenta"},
    {"type": "cpu", "key": "   CPU      ", "keyColor": "magenta"},
    {"type": "gpu", "key": "   GPU      ", "keyColor": "magenta"},
    {"type": "memory", "key": "   RAM      ", "keyColor": "magenta"},
    {"type": "swap", "key": "   SWAP     ", "keyColor": "magenta"},
    {"type": "disk", "key": "   Disk     ", "keyColor": "magenta"},
    {"type": "battery", "key": "   Battery  ", "keyColor": "magenta"},
    {"type": "custom", "format": ">-----------<+>----------------------------------<", "outputColor": "separator"},
    "break",
    {"type":"colors", "symbol": "block", "paddingLeft": 9}
  ]
}
```
create `~/.config/fastfetch/config_small.jsonc` file tith Below-Contents:\
```jsonc
{
  "logo":{"source":"arch_small"},
  "display":{
    "color":{"output":"cyan"},
    "separator":""
  },
  "modules":[
    {"type":"kernel", "key":"[_/\\arch___> ", "keyColor":"blue"},
    {"type":"packages", "key":"[_Packages_> ", "keyColor":"green", "outputColor":"white"},
    {"type":"localip", "key":"[_Local_IP_> ", "keyColor":"green", "outputColor":"white"},
    {"type":"memory", "key":"[_RAM______> ", "keyColor":"magenta", "format":"[{3}] {1} / {2}"},
    {"type":"swap", "key":"[_SWAP_____> ", "keyColor":"magenta", "format":"[{3}] {1} / {2}"},
    {"type":"disk", "key":"[_Disk_____> ", "keyColor":"magenta", "format":"[{3}] {1} / {2} {9}"},
    {"type":"battery", "key":"[_Battery__> ", "keyColor":"magenta", "format":"[{4}] {5}"},
    "break",
    {"type":"colors", "paddingLeft":9, "symbol":"circle"}
  ]
}
```
- - - -
`note`: Thanks for [Carter Li](https://github.com/CarterLi) and other Related-Developers, Configuration like Above has been added to ***Official-Fastfetch-Exsamples***\
now you can directly test it by run `fastfetch --load-config examples/22.jsonc` along with trying out other developer's config too
- - - -
clear alias and fastfetch alias\
create a file `/usr/local/bin/alien_fastfetch` with content below
```bash
#!/usr/bin/bash
(($(command tput cols) > 120)) && command fastfetch "$@" || command fastfetch --config "$HOME"/.config/fastfetch/config_small.jsonc "$@"
```
create a file `/usr/local/bin/alien_clear` with content below
```bash
#!/usr/bin/bash

case "$1" in
    '')
        command clear
        command tput cup 4 0
        command alien_fastfetch
    ;;
    *)
        command clear "$@"
    ;;
esac
```
then append `/etc/bash.bashrc` with
```bash
alias lsblk='alien_fastfetch'
alias clear='alien_clear'
```
- - - -
this enable fastfetch automatic switch configfile to small while terminal too small\
now clear screen will flush screen with fastfetch\
and you can use `clear` command as `fastfetch`.\
you even can feed `fastfetch` **--options** to `clear` command
- - - -
- generate [top](https://en.wikipedia.org/wiki/Top_(software)) command Config-File
```py
        top # open top task manager first
```
- - - -
suggested configuration:\
press key `Z` once to turn on color view and\
press `Shift` + `Z` to toggle your color favor\
press key `T` twice to get solid CPU usage graph\
press key `M` once to get Memory usage graph\
press `Shift` + `M` to show tasks by Memory usage\
press `Shift` + `V` to get COMMAND hierarchy view\
press key `D` once to set refresh delay, lower to 0.1 or higher above 3.0\
press key `B` once switch to hilight mode then\
press key `X` once to hilight tasks sorting column\
press `Shift` + `W` to generate config file for current user\

top Config-File is generated to `~/.config/procps/toprc`
- - - -
- wget

install [wget](https://archlinux.org/packages/extra/x86_64/wget/)
```py
        pacman -Syu wget
```
useful wget alias to add into `/etc/bash.bashrc`
```bash
alias wget='wget -c'
```
- less

install [less]()
```py
        pacman -Syu less
```
less alias
```bash
alias less='less -r'
alias more='less -r'
```
append Above-Contents to `/etc/bash.bashrc`
- vim

install [vim](https://archlinux.org/packages/extra/x86_64/vim/)
```py
        pacman -Syu vim
```
minimal configuration
```lua
:set number
:set nowrap
:set cursorline
:set foldmethod=indent
:set expandtab
:set tabstop=4
:set softtabstop=4
:set shiftwidth=4
:set autoindent
:set smartindent
:set incsearch
:set hlsearch
```
add Above-Contents to your `/etc/vimrc` file
- cal and calcurse

install [calcurse]() first
```py
        pacman -Syu calcurse
```
then Create a Directory `/etc/terminal-colors.d`
```
        mkdir /etc/terminal-colors.d
```
and Make a File `/etc/terminal-colors.d/cal.scheme` with Below-Contents
```lua
header 1;33;40
today 0;30;42
workday 1;37;40
weekend 0;31;40
```
finally Append below Cal-Alias to `/etc/bash.bashrc`
```bash
cal() {
  case $1 in
    -1|month|--month|single|--single|one|--one)
      command echo -e '\e[m-C-C-C-C-C-C-C-C-C-C-.\n---------------------|'
      command cal --color=always -1
      command echo -e '\e[m_____________________|' ;;
    -3|three|--three|triple|--triple)
      command echo -e '\e[m-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-.\n-----------------------------------------------------------------|'
      command cal --color=always -3
      command echo -e '\e[m_________________________________________________________________|' ;;
    -y|-12|year|--year)
      command echo -e '\e[m-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-C-.\n-------------------------------------------------------------------|\e[1;31;40m'
      command cal --color=always -y
      command echo -e '\e[m___________________________________________________________________|' ;;
    help|--help|-h)
      command echo -e 'Options:\e[1;35;40m- - - - - - - - - - - - - - - - - - - - - - + - - - - - - - - - - - - - - - - -\e[1;37;40m
  -1, month, single, one, --month, --single, --one  \e[1;35;40m| \e[1;37;40mshow single month calendar
  -3, three, --three                                \e[1;35;40m| \e[1;37;40mshow triple month calendar
  -y, -12, year, --year                             \e[1;35;40m| \e[1;37;40mshow twelve month calendar
\e[1;35;40m- - - - - - - - - - - - - - - - - - - - - - - - - - + - - - - - - - - - - - - - - - - -\e[m'
      command calcurse -h | command sed 's#calcurse#cal#g' | command grep --color=always '\-\|' ;;
    *)
      command calcurse "$@" ;;
    esac
}
```
- - - -
Licence: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
