# PICKit 3 Issues

**Problem:**
After trying to program in MPLAB X IDE using the PICKit 3, I get this error:

> Your PICkit 3 firmware version 01.22.08 is too old. You must have firmware version 01.26.10 or higher to use MPLAB X.

**Solution:**

_This is not the most accurate set of steps I have ever written, but it is in the correct direction. Please note that you may have to do some of your own tinkering. _

This issue can be solved by downloading the stand-alone programmer <a href=http://ww1.microchip.com/downloads/en/DeviceDoc/PICkit3%20Programmer%20Application%20v3.10.zip>here</a>.

Download this to your downloads folder and unzip everything. In the application setup, run the PICKit 3 setup file to install it. 

Now, you should be able to run the PICKit 3 stand-alone programmer program. It may give you a warning saying, "this programmer is in MPLAB mode. This should not cause you any issues. 

Go to tools > download PICKIT3 OS. This will open a browser look for a file. In the folder you downloaded previously, there is a "PICkit3 Programmer Firmware Source v2.00.05." Select the "PK3OSV020005.hex" file as the OS. It should use this to install the PICKit 3.

Then, connect the PICKit to your board. Select PIC24F as a target device in the PICKit 3 stand-alone programmer. Next, read from the device. Then verify the device. Then, you should be able to change the mode of the programmer back to MPLAB mode. 

Exit the program and try to use the PICKit 3 again. 

**Student Edit:** Note that if this **doesn't fix** the problem, and the Connection Fails in MPLAB X, that you should manually go back in the stand-alone programmer > tools > Revert to MPLAB mode.
I was stuck for a couple of hours trying everything to get MPLAB X to actually Debug with my PICkit 3, and this was the only thing that would fix it.

**Problem:**
After trying to program in MPLAB X IDE using the PICKit 3, I get this error:

```
Communications tool not available, not working, or something.
```

**Solution:**

Right click on the project. Go to properties. In the left panel, click PICKit 3. Click reset in the upper right hand corner of the window and then press 'apply.' Try programming the device again.