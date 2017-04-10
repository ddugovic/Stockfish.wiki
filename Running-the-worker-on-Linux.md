### Ubuntu 16.10 or later

To use fishtest on a minimal Debian/Ubuntu Server (suggested Ubuntu 16.10 or later, the Stockfish tuning branch triggers a gcc bug in Ubuntu 16.04) ensure that your system meets the requirements:
```
sudo apt update -y
sudo apt install -y python git build-essential
```

### Setup fishtest

You can download fishtest directly from Github:

https://github.com/ianfab/fishtest/archive/master.zip

or, in case you have a git installation, you can clone it.

```
git clone https://github.com/ianfab/fishtest.git
```

It is recommended for security reasons to create a separate user for the fishtest worker since you're essentially running arbitrary code/instructions. This way testing multi variant stockfish can have no impact on your primary accounts and configuration.
```
sudo useradd -m mvfishtest
```
Download fishtest:
```
sudo -i -u mvfishtest wget https://github.com/ianfab/fishtest/archive/master.zip
sudo -i -u mvfishtest unzip master.zip
```

### Get username/password for fishnet

In case you have not done so already, get a new account/password on fishtest:

http://35.161.250.236:6543/signup

## Launching the worker

To launch the worker open a console window and run the following command, providing your username and password and the concurrency (the suggested concurrency value for a PC with a light load is the number of physical cores - 1).

```
sudo -i -u mvfishtest python fishtest-master/worker/worker.py --concurrency <n_cores> <username> <password>
```
or, after the first access, a simple
```
sudo -i -u mvfishtest python fishtest-master/worker/worker.py
```


On Linux, you can use the `nohup` command to run the worker as a background task.
```
sudo -i -u mvfishtest nohup python fishtest-master/worker/worker.py &
```

### Running the worker on RHEL/CentOS
Since the default version of GCC doesn't support C++11, you can install the developer toolset, which adds a newer version of GCC. It installs side-by-side seamlessly: https://www.softwarecollections.org/en/scls/rhscl/devtoolset-6/

Then, create a file called launch_worker.sh, with these commands:
```
#!/bin/bash
source scl_source enable devtoolset-6
sudo -i -u mvfishtest nohup python fishtest-master/worker/worker.py &
```
And use that to launch the worker.

### Override default make command

Once launched, fishtest will automatically connect to host, download the book, the cutechess-cli game manager and the engine sources that will be compiled according to the type of worker platform. If default make command is not suitable
for you, then you can create a `custom_make.txt` file in *fishtest-master/worker* directory, containing a single line command that fishtest will run to compile the sources (you can also add the flag -j <n_jobs> to lower the compile time, use all the cores to speedup the building process)

 * 32 bit Windows:

   ``
    make profile-build ARCH=x86-32 COMP=gcc -j <n_jobs>
   ``

 * old CPU:

   ``
    make profile-build ARCH=x86-64 COMP=gcc -j <n_jobs>
   ``

 * Sandy Bridge and Ivy Bridge CPU:

   ``
     make profile-build ARCH=x86-64-modern COMP=gcc -j <n_jobs>
   ``

 * Haswell and later CPU:

   ``
    make profile-build ARCH=x86-64-bmi2 COMP=gcc -j <n_jobs>
   ``