## Raspberry Pi Ubuntu Server

### About:
The objective of this script is to provide a quick and minimal install to set up ARM Ubuntu Core. <br><br>
The code was tested on Raspberry PI 4 and Zero 2 on Ubuntu Core 22.04 LTS. The process will require a stable internet connection and plenty of time to install dependencies/packages. Keep in mind no Desktop Environment/GUI is being installed during this process. 



### Important:
During tests on both micro boards, APT suffered from databases being locked. Therefore, the code will use DPKG to gather new server lists and recreate them.

### Usage:
The script is written in Bash, to utilise it use the following commands: <br>
``sh rpi_ubuntu.sh`` <br>
In case you get exceptions try this command: <br>
``bash rpi_ubuntu.sh`` 

### List of packages:
- NeoVim
- Git
- zsh
- wget
- Lua
- htop
- nodejs
- npm
- build-essential
- llvm
- clang
- dpkg-dev
- golang
- kitty 
- nala
- python3-pip

