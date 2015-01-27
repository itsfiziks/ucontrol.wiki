To have this work, you need to install 32-bit binaries. Most systems today are 64-bit, so this will require some commands in the terminal:

```
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install libc6:i386
sudo apt-get install libncurses5:i386
sudo apt-get install libstdc++6:i386
```

This should allow your system to find the necessary 32-bit binaries from the package manager. Next, you will use:

```
 sudo apt-get install libc6:i386 libx11-6:i386 libxext6:i386 libstdc++6:i386 libexpat1:i386
```


