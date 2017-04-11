### Setup Python on Windows

On Windows you will need to install Python 2.7.x (not 3.x series), choose 32 or 64 bit according your Windows version:
* [Python 2.7.13 32-bit](https://www.python.org/ftp/python/2.7.13/python-2.7.13.msi)
* [Python 2.7.13 64-bit](https://www.python.org/ftp/python/2.7.13/python-2.7.13.amd64.msi)

### Setup fishtest

You can download fishtest directly from Github:

https://github.com/ianfab/fishtest/archive/master.zip

or, in case you have a git installation, you can clone it.

```
git clone https://github.com/ianfab/fishtest.git
```

### Get username/password for fishnet

In case you have not done so already, get a new account/password on fishnet:

http://35.161.250.236:6543/signup

### MinGW-w64 & MSYS2

MSYS2 is a collection of GNU utilities, based on modern Cygwin (POSIX compatibility layer) and MinGW-w64, to allow building of Windows applications which depend on traditionally UNIX tools to be present.
Warning: MSYS2 might not work with Windows XP and Windows Server 2003.

1. download and install [MSYS2](http://msys2.github.io/) using the default settings. Use the 64 bit or 32 bit installer according your operating system and follow the official instruction to update the MSYS2 packages.

2. install *make* and *MinGW* packages (64 bit or 32 bit according your operating system):
  * 64 bit: at prompt run `pacman -S make mingw-w64-x86_64-gcc`
  * 32 bit: at prompt run `pacman -S make mingw-w64-i686-gcc`

3. in *fishtest-master/worker* directory, create a text file named *fishtest.bat* and copy in it the text below (write the \<n_cores\> that you want dedicate to fishtest, and your fishtest's \<username\> and \<password\>)
  * 64 bit Windows:
  ````
  @echo off
  SET PATH=C:\msys64\mingw64\bin;C:\msys64\usr\bin;%PATH%
  cmd /k C:\Python27\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
  ````
  * 32 bit Windows:
  ````
  @echo off
  SET PATH=C:\msys32\mingw32\bin;C:\msys32\usr\bin;%PATH%
  cmd /k C:\Python27\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
  ````

4. you MUST override the default `mingw32-make` command (the non standard MSYS's make command used by the worker) writing a `custom_make.txt` file in *fishtest-master\worker* directory, according the architecture of your CPU (you can also add the flag `-j <n_jobs>` to lower the compile time, use all the cores to speedup the building process):
 * 32 bit Windows:

   ``
    make profile-build ARCH=x86-32 COMP=mingw -j <n_jobs>
   ``

 * old CPU:

   ``
    make profile-build ARCH=x86-64 COMP=mingw -j <n_jobs>
   ``

 * Sandy Bridge and Ivy Bridge CPU:

   ``
     make profile-build ARCH=x86-64-modern COMP=mingw -j <n_jobs>
   ``

 * Haswell and later CPU:

   ``
    make profile-build ARCH=x86-64-bmi2 COMP=mingw -j <n_jobs>
   ``
5. start the worker executing *fishtest.bat* (e.g double click on *fishtest.bat*)
