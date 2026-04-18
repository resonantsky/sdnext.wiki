# SD.Next with WSL on Windows

## WSL: Windows Subsystem for Linux

WSL is a way to run Linux inside Windows virtual machine thus having full Linux feature set without needing to have separate Linux installation

Step-by-step guide to install WSL2 distro on Windows 10/11 and configure it for SD.Next development  

Guide is targeted towards nVidia GPUs where WSL support is available out-of-the-box  
Additional GPU vendors may be supported, but are not covered by this guide

Assumption is that WSL requirements from OS side are already installed and GPU has recent drivers installed  

## WSL Installation

### Verify WSL

> [!IMPORTANT]
> WSL requires virtualization to be enabled in BIOS  
> Note that this is not compatible with some overclocking tools such as Intel's XTU  

Make sure that wsl subsystem is installed:  
From *command prompt*:  
> wsl --status  
> wsl --version

    Default Version: 2
    WSL version: 2.2.1.0
    Kernel version: 5.15.150.1-2
    WSLg version: 1.0.60
    MSRDC version: 1.2.5105
    Direct3D version: 1.611.1-81528511
    DXCore version: 10.0.25131.1002-220531-1700.rs-onecore-base2-hyp
    Windows version: 10.0.22635.3430

### Install WSL

Pick Linux distro to use:

> wsl --list --online

    NAME                            FRIENDLY NAME
    AlmaLinux-8                     AlmaLinux OS 8
    AlmaLinux-9                     AlmaLinux OS 9
    AlmaLinux-Kitten-10             AlmaLinux OS Kitten 10
    Debian                          Debian GNU/Linux
    FedoraLinux-42                  Fedora Linux 42
    SUSE-Linux-Enterprise-15-SP5    SUSE Linux Enterprise 15 SP5
    SUSE-Linux-Enterprise-15-SP6    SUSE Linux Enterprise 15 SP6
    Ubuntu                          Ubuntu
    Ubuntu-24.04                    Ubuntu 24.04 LTS
    archlinux                       Arch Linux
    kali-linux                      Kali Linux Rolling
    openSUSE-Tumbleweed             openSUSE Tumbleweed
    openSUSE-Leap-15.6              openSUSE Leap 15.6
    Ubuntu-18.04                    Ubuntu 18.04 LTS
    Ubuntu-20.04                    Ubuntu 20.04 LTS
    Ubuntu-22.04                    Ubuntu 22.04 LTS
    OracleLinux_7_9                 Oracle Linux 7.9
    OracleLinux_8_7                 Oracle Linux 8.7
    OracleLinux_9_1                 Oracle Linux 9.1

Recommended is **Ubuntu-22.04 LTS**  
Install it:

> wsl --install -d Ubuntu-24.04

    Installing: Ubuntu 24.04 LTS

When prompted to create user and password, provide them (in this example we'll use `myuser`)  
After installation completes you'll automatically be placed in the *bash* shell of the new distro  

*Note*: WSL installation does not allow to pick distro friendly name or location, those can be changed later  

### Update WSL

From *bash*:  
> sudo apt update  
> sudo apt dist-upgrade  

**ubuntu 24.04** already comes with **python** and **git**, so no need to install them  
but we do need to install **venv** tools:

> sudo apt install python3.11-venv python3-pip  
> python3 --version  
> git --version  

    Python 3.11.12
    git version 2.43.0

Also, required NV libs are already present and linked which makes using nVidia GPU with this distro very easy  

### Memory

By default WSL allocates 50% of total memory on Windows  
If you want to give WSL option to use more memory, increase memory limits  

For example, edit WSL configuration
> `C:\Users\<username>\.wslconfig`

    [wsl2]
    swap=0
    nestedVirtualization=false
    debugConsole=false
    memory=51539607552

This will allocate 48GB (48 * 1024^3) to WSL

> [!WARNING]
> Keep in mind that WSL allocated memory should be  
> total available memory - reserved memory required for Windows,  
> so don't go overboard  

### Move WSL

This step is *optional* if you want to move WSL2 distro to another location  
Default installation path is `%USERPROFILE%\AppData\Local\Packages\<PackageName_with_ID>\LocalState\ext4.vhdx`  
For example: `C:\Users\mandiv\AppData\Local\Packages\CanonicalGroupLimited.Ubuntu24.04LTS_79rhkp1fndgsc\LocalState\ext4.vhdx`  

In this example we'll move it to `D:\WSL\` and use friendly name `MyUbuntu`  

From command prompt:  
Shutdown WSL
> wsl --shutdown  
> wsl --list --verbose  

    Ubuntu-24.04    Stopped         2

Move file to new location:
> move ext4.vhdx D:\WSL\

Unregister old installation, register new one and set it as default:
> wsl --unregister Ubuntu-24.04  
> wsl --import-in-place MyUbuntu D:\WSL\ext4.vhdx  
> wsl --set-default MyUbuntu  

### Advanced

For advanced WSL settings, see original documentation: <https://learn.microsoft.com/en-us/windows/wsl/wsl-config>  

## SD.Next Installation

### Install SD.Next

Start from Windows using WSL shortcut or from command prompt:
> wsl --distribution MyUbuntu --user myuser

And then from *bash*:

> cd  
> git clone <https://github.com/vladmandic/sdnext/> sdnext  
> cd sdnext  
> ./webui.sh --debug  

    Create and activate python venv
    Launching launch.py...
    Starting SD.Next
    Logger: file="/home/vlado/sdnext/sdnext.log" level=DEBUG size=64 mode=create
    Python 3.10.12 on Linux
    Version: app=sd.next updated=2024-04-06 hash=e783b098 branch=master url=https://github.com/vladmandic/sdnext//tree/master
    Platform: arch=x86_64 cpu=x86_64 system=Linux release=5.15.150.1-microsoft-standard-WSL2 python=3.10.12
    ...
    nVidia CUDA toolkit detected: nvidia-smi present
    ...
    Device: device=NVIDIA GeForce RTX 4090 n=1 arch=sm_90 cap=(8, 9) cuda=12.1 cudnn=8902 driver=551.86
    ...
    Local URL: http://127.0.0.1:7860/
    ...
    Startup time: 10.98 torch=1.90 gradio=0.40 libraries=0.88 extensions=0.52 face-restore=6.00 ui-en=0.09 ui-control=0.06 ui-extras=0.13 ui-settings=0.13 ui-extensions=0.25 launch=0.21 api=0.05 app-started=0.12

*Note*: This will install sdnext into `/home/myuser/sdnext`, but feel free to modify path as desired  

Now just use your browser to navigate to specified url and that's it

### Configure SD.Next

If you want to share entire configuration (config files, extensions, output folders, models, etc)  
between different SD.Next installations, start SD.Next with `--data-dir` cmd flag  

For example, to access previous Windows data on `C:\SDNext`, use `./webui.sh --data-dir /mnt/c/SDNext`

or if you want to share just models, use `--model-dir` cmd flag, for example `./webui.sh --model-dir /mnt/c/SDNext/models`

## Additional Info

### Additional Packages

If you're using some other distro than recommended one,  
you may need to install additional packages such as:

- upgrade python (if its below 3.9) or downgrade pthon (if its above 3.12)

> sudo apt install python3.11 python3.11-venv python3-pip  
> export PYTHON=/usr/bin/python3.11

and potentially manually install nvidia libraries

> sudo apt install nvidia-cudnn libgl1

### Memory Optimizations

See [Malloc](Malloc) for details on how to optimize memory usage  

### Dev vs Master

to switch to to use development version of SD.Next:

> git pull
> git checkout dev

to switch back to master:

> git checkout master

### Faster Storage Access

WSL access to mounted drives (`/mnt/c`) is slow  
Optionally install SMB client (`samba`) in Ubuntu, export models folder from Windows and mount it in WSL over loopback:  

1. Select a folder in Windows you'd like to access from WSL and create a share for that folder  

2. Make sure you have the cifs tools installed for mounting the folder:  

> sudo apt install cifs-utils

1. Create credentials file `.cred` in your home folder (e.g. `/home/myuser/.cred`) with the following content:

```shell
touch .cred
chmod 600 .cred
echo "username=yourwindowsusername" >> .cred
echo "password=yourwindowspassword" >> .cred
```

> [!TIP] How to get internal-loopback IP of your Window host?
> `ip route show | grep -i default | awk '{ print $3}'`

1. Then mount the folder in WSL:

```shell
sudo mount -t cifs -o async,noatime,rw,mfsymlinks,iocharset=utf8,uid=1000,vers=3.1.1,cache=loose,nostrictsync,resilienthandles,cred=/home/myuser/.cred //$HOST_IP/Models /mnt/models
```
