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


[Git Deskktop](https://central.github.com/deployments/desktop/desktop/latest/win32) **Install with your github account and clone using URL**

![image](https://user-images.githubusercontent.com/84041391/233754962-5c28c5e7-9c91-4ca3-8862-91f79e68dbb9.png)

Next we switch to Dev branch 

![image](https://user-images.githubusercontent.com/84041391/233754991-bb94b133-74d5-4e2c-9563-cf5279d93202.png)

Next click Fetch 

![image](https://user-images.githubusercontent.com/84041391/233755011-a14ef259-0367-4a74-8cfc-781d1a560358.png)

[Visual Studio Community 2022](https://visualstudio.microsoft.com/vs/community/) **During setup click C++ development**
![vcc](https://user-images.githubusercontent.com/84041391/163289227-6fdfd616-edeb-4314-b29c-9a5ed50aa1c5.png)


**Visual Studio 2019+ is the only currently supported build environment, and only the 32-bit X86/WIN32 build**

You must use the ZAPD that is included with this repository, and not the main branch as it is modified.

Step 2 Follow what is below!

### PAL 1.0 RETAIL ROM
If you are using the EUR PAL 1.0 retail rom,

make sure baserom_original.z64 or baserom_original.n64 is inside the correct folder as shown below:
`\ooot\roms\PAL_1.0\` 

![rom pal](https://user-images.githubusercontent.com/84041391/163308550-bc9afea2-ce38-4021-bafc-2a83c63d9b85.png)


iF the roms hash is not correct it won't extract the assets and continue. `"hash_md5": ["c02c1d79679f7ceb9a3bde55fff8aa13"] `

Open command prompt and type:

```
cd .\source\repo\ooot 
```

![image](https://user-images.githubusercontent.com/84041391/233755375-b20fd588-1879-4f8f-a2cb-c5c1bd590ea3.png)


after it's done type:

![image](https://user-images.githubusercontent.com/84041391/233755385-f85fbc3b-e1ad-4766-aa9e-0c364356b44c.png)

```
python setup.py -b PAL_1.0
```

### EUR Masterquest Debug ROM
if you are using the EUR Master Quest Debug rom.

make sure baserom_original.z64 or baserom_original.n64 is inside the correct folder as shown below:
`\ooot\roms\EUR_MQD\`

![rom mq](https://user-images.githubusercontent.com/84041391/163308745-19d57f25-8ec7-45fb-9874-c0ddd865c50f.png)


if the roms hash is not correct it won't extract the assets and continue. `"hash_md5": ["f0b7f35375f9cc8ca1b2d59d78e35405", "8ca71e87de4ce5e9f6ec916202a623e9"`

Open command prompt and type:

```
cd .\source\repo\ooot 
```

![image](https://user-images.githubusercontent.com/84041391/233755375-b20fd588-1879-4f8f-a2cb-c5c1bd590ea3.png)

run this command next to extract the assets from the rom. (baserom_original.z64 must exist in the directory `\ooot\roms\EUR_MQD\`)

![image](https://user-images.githubusercontent.com/84041391/233755458-da107be7-65ab-4bd1-b897-3f83ea3a31e5.png)

```
python setup.py -b EUR_MQD
```

Open `OOT.sln`, you will find this in `\ooot\vs` 
![sln](https://user-images.githubusercontent.com/84041391/163309469-165d0695-bbac-4838-ab1e-c09b29ccfb8f.png)

make sure `Debug - Win32** or **Release - Win32` is selected, then hit build.

Next Right click AziAudio and Build

![image](https://github.com/blawar/ooot/assets/84041391/c61a2d25-35eb-4ab3-ae53-9635ea4b8878)

make sure `Debug - Win32** or **Release - Win32` is selected, then hit build.

Once the build completes, press F5 to start it if you are testing code but if you are compiling to play right click `oot` on the side and click build.

## How to Enable 60FPS

`git checkout dev`

`git pull origin dev`

`git submodule update --init --recursive`

`python setup.py -b PAL_1.0`

And compile as normal! when in game press F7 to go back to 20FPS and F8 to go up to 30FPs 60FPs and 120FPS!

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

sudo dpkg --add-architecture i386
sudo apt update
sudo apt install gcc-multilib g++-multilib
sudo apt install libsdl2-dev
sudo apt install libsdl2-dev:i386
sudo apt install libpng-dev
sudo apt install libfreetype6-dev
sudo apt install libfreetype6-dev:i386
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
sudo dnf in SDL2-devel
sudo dnf in meson
sudo dnf in python3-pip
sudo dnf in libpng
sudo dnf in g++

setup.py -b EUR_MQD
meson setup linux --cross-file x86-linux-gnu
cd linux
ninja
```