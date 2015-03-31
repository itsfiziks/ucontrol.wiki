To have this work, you need to install 32-bit binaries. Most systems today are 64-bit, so this will require some commands in the terminal:

```
sudo dpkg --add-architecture i386
sudo apt-get update
```

This should allow your system to find the necessary 32-bit binaries from the package manager. Next, you will use:

```
 sudo apt-get install libc6:i386 libx11-6:i386 libxext6:i386 libstdc++6:i386 libexpat1:i386
```

After these are installed, you should be able to install MPLAB from the downloaded scripts with:

```
sudo sh ./[Name of MPLABX script].sh
```

**Problem:** I have made a project but it does not seem to be able to find the p24fj64ga002.h file. I have it included in the project and it shows that it can find the file, but the compiler underlines nearly everything.

**Solution:** Make sure the include statement is the exact case-sensitive name of the header file. In other words, "p24fj64ga002.h" is wrong if the file name is "p24FJ64GA002.h." Use the exact file name.

