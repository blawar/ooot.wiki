## How to Acquire the ROM needed

You must get that on your own and please do not ask for that in the discord due to discord's TOS.

You can compare the MD5 at the site below.

https://www.romhacking.net/hash/

PAL 1.0 MD5 

`9526b263b60577d8ed22fb7a33c2facd`

EUR MQD MD5 

`f0b7f35375f9cc8ca1b2d59d78e35405`

[MattsCreative](https://youtu.be/k1fjHLU9gGU) has a great videos and tutorial on how to compile this project Below: 

[Compiling The dev branch for 30FPS - 60FPS and 120FPS](https://www.youtube.com/watch?v=khiLvG3psPM)

[How to use OOT Builder](https://youtu.be/pZi0r6g3YJ8)

### The Easy Way OOT Builder

Go here `https://github.com/nitrostemp/OOOT-HELPER-GUI/releases/`

Grab the newest release and unzip it.

Place Your rom next to the `OOOT GUI.exe`

next run `OOOT GUI.exe` as Admin

click `Install tools , clone and compile`

![image](https://user-images.githubusercontent.com/84041391/169138316-9abebef8-df20-4621-b36d-c68e8383cee7.png)

And enjoy the ride.


### Windows and Required Programs

Step one install all required Programs below

[Python 3.10](https://www.python.org/downloads/) **Add to path during the install**

![68747470733a2f2f692e696d6775722e636f6d2f4544326c5139512e706e67](https://user-images.githubusercontent.com/84041391/163289314-75bf3467-9506-4df6-bdf8-ece6a7114792.png)


[Git](https://git-scm.com/) **Choose x64 Build and Use the git bash to clone the repo and to run setup.py**

[Visual Studio Community 2019](https://my.visualstudio.com/Downloads?q=visual%20studio%202019&wt.mc_id=o~msft~vscom~older-downloads) **During setup click C++ development**
![vcc](https://user-images.githubusercontent.com/84041391/163289227-6fdfd616-edeb-4314-b29c-9a5ed50aa1c5.png)


**Visual Studio 2019+ is the only currently supported build environment, and only the 32-bit X86/WIN32 build**

You must use the ZAPD that is included with this repository, and not the main branch as it is modified.

Step 2 Follow what is below!

### PAL 1.0 RETAIL ROM
If you are using the EUR PAL 1.0 retail rom,

make sure baserom_original.z64 or baserom_original.n64 is inside the correct folder as shown below:
`\ooot\roms\PAL_1.0\` 

![rom pal](https://user-images.githubusercontent.com/84041391/163308550-bc9afea2-ce38-4021-bafc-2a83c63d9b85.png)


iF the roms hash is not correct it won't extract the assets and continue. 

PAL 1.0 MD5 `9526b263b60577d8ed22fb7a33c2facd`

Open git Bash or command prompt and type:
``git clone --recursive https://github.com/blawar/ooot.git``

![git clone](https://user-images.githubusercontent.com/84041391/163308082-4af59ab6-4956-405e-96a3-63b6407b32be.png)


after it's done type `cd ooot` 

![cd ooot](https://user-images.githubusercontent.com/84041391/163308108-2c0bb792-9535-41b3-acd1-942730183f3e.png)

run this command next to extract the assets from the rom. (baserom_original.z64 must exist in the directory `\ooot\roms\PAL_1.0\`)

![pal](https://user-images.githubusercontent.com/84041391/163309103-8936c210-5532-45ab-b3f1-f3f21b04f1f7.png)

```
python setup.py -b PAL_1.0
```

### EUR Masterquest Debug ROM
if you are using the EUR Master Quest Debug rom.

make sure baserom_original.z64 or baserom_original.n64 is inside the correct folder as shown below:
`\ooot\roms\EUR_MQD\`

![rom mq](https://user-images.githubusercontent.com/84041391/163308745-19d57f25-8ec7-45fb-9874-c0ddd865c50f.png)


if the roms hash is not correct it won't extract the assets and continue. 

EUR MQD MD5 `f0b7f35375f9cc8ca1b2d59d78e35405`

Open git Bash or command prompt and type:

``git clone --recursive https://github.com/blawar/ooot.git``

![git clone](https://user-images.githubusercontent.com/84041391/163308776-13aa98c0-7e5a-4e00-9b2c-4c44e67ecc89.png)

after it's done type `cd ooot` 

![cd ooot](https://user-images.githubusercontent.com/84041391/163308819-37bec5b7-1b30-4964-bacf-6213d45a4c01.png)

run this command next to extract the assets from the rom. (baserom_original.z64 must exist in the directory `\ooot\roms\EUR_MQD\`)

![mq](https://user-images.githubusercontent.com/84041391/163309044-3956df29-5e0c-4325-8d53-c9009199ebd5.png)

```
python setup.py -b EUR_MQD
```

Open `OOT.sln`, you will find this in `\ooot\vs` 
![sln](https://user-images.githubusercontent.com/84041391/163309469-165d0695-bbac-4838-ab1e-c09b29ccfb8f.png)



make sure `Debug - Win32** or **Release - Win32` is selected, then hit build.

Once the build completes, press F5 to start it if you are testing code but if you are compiling to play right click `oot` on the side and click build.

## How to Enable 60FPS

`git checkout dev`

`git pull origin dev`

`git submodule update --init --recursive`

`python setup.py -b PAL_1.0`

## How to update local repo

open git bash type:

`cd ooot`

`git pull`

`python setup.py -b PAL_1.0`

`python setup.py -b EUR_MQD`

and Open `OOT.sln`, you will find this in `\ooot\vs` make sure `Debug - Win32** or **Release - Win32` is selected, then hit build.

![release](https://user-images.githubusercontent.com/84041391/163309769-b4573b11-4650-4563-90a3-56cfef390206.png)
![debug](https://user-images.githubusercontent.com/84041391/163309770-859ea356-345a-4e6e-871c-3ffceba7c36a.png)


### macOS

Not currently supported, however a makefile and porting of GLideN64 would allow this and a PR is welcome.

### Linux (Native or under WSL / VM)
Linux does not currently work.  The below steps are for development purposes.

```
Debian/Ubuntu

sudo apt install gcc-multilib g++-multilib
sudo apt install libsdl2-dev
sudo apt install libpng-dev
sudo apt install python3
sudo apt install python3-pip
sudo apt install meson

Arch Linux

edit /etc/pacman.conf annd go to the bottom uncomment multilib so remove the # do not touch testing.

sudo pacman -S gcc lib32-gcc-libs
sudo pacman -S sdl2 lib32-sdl2
sudo pacman -S meson
sudo pacman -S python-pip
sudo pacman -S libpng

Fedora Linux

sudo dnf in gcc
sudo dnf in sdl2-devel
sudo dnf in meson
sudo dnf in python3-pip
sudo dnf in libpng

setup.py -b EUR_MQD
meson setup linux
cd linux
ninja
```
