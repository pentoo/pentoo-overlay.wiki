<a href="http://pentoo.ch"><img src="https://github.com/pentoo/pentoo-overlay/wiki/images/pentoo1.png"></a>

**BIOS and UEFI Bootable USB :: Quick Install**

*Creating on GNU/Linux*

This method is recommended due to its simplicity. **This will irrevocably destroy all data on /dev/sdx**

Run the following command, replacing /dev/sdx with your drive, e.g. /dev/sdb. (do not append a partition number, so do not use something like /dev/sdb1)

```
dd bs=512k if=/path/to/pentoo-amd64-hardened-2015.0_RC*.iso of=/dev/sdx && sync
```

*Creating on Windows*

If you’re running under Windows, you’ll need to download the Win32 Disk Imager utility:

<a href="http://sourceforge.net/projects/win32diskimager/"><img src="https://a.fsdn.com/con/app/proj/win32diskimager/screenshots/win32-imagewriter.png"></a>

*Creating on OS X*

Run the following command, replacing /dev/diskx with your drive, e.g. /dev/disk7.

```
sudo dd if=/path/to/pentoo-amd64-hardened-2015.0_RC*.iso of=/dev/diskx bs=1m
```



Discussion and support available on irc.freenode.net  **#pentoo**