# **__How to add Asian fonts onto a Zune 1st Gen with the firmware 1.X__**
+ *What's the point of all of this ?*

To be able to had Asian characters (Like 起死回生の一発) onto a 1st Gen Zune 30Gb (no other models) with only a 1.X firmware (the other ones being encrypted). Since we can add fonts files (.ttf) we can add wathever we want but we can't replace existing files onto the Windows system folder.

+ *Woah this seems really hard !*

It is, it takes a lot of patience and some computing skills.

+ *Ok should I do it ?!*

I don't think that's a good idea... The firmware 1.X is only compatible with the first Zune Software version (that is just a ripoff of Windows Media Player with a skin) and to had Asian characters onto a Zune Gen 1 / 2 [there is an easier way with this homebrew that act like a media player showing Asian char](https://onedrive.live.com/?authkey=%21APGZWB8OY8tE9Xo&id=8EA7CE299BC476C%21214453&cid=08EA7CE299BC476C) too.

+ *What's the point ?*

Well since we can add files onto the Zune we can maybe create a "custom firmware" or any weird hack with it but we can only add files, not replace them.

### You'll need :

-Administrator rights on your computer

-A Virtual Machine or a computer with Windows 7 or older + Another one to quickly reset the Zune to a more recent version (optional, for troubleshooting purpose)

-Zune firmware from 1.0 to 1.4 that is signed by Microsoft ([can be found here](https://onedrive.live.com/?authkey=%21APGZWB8OY8tE9Xo&id=8EA7CE299BC476C%21225445&cid=08EA7CE299BC476C))

-Zune Software 1.3.5728.0 **ONLY !** ([can be found here](https://onedrive.live.com/?authkey=%21APGZWB8OY8tE9Xo&cid=08EA7CE299BC476C&id=8EA7CE299BC476C%21218786&parId=8EA7CE299BC476C%21199112))

-(Zune.RE.zip)[https://www.mediafire.com/?qipbdc8p4qizx]

-Any Java version should do the trick to run the .jar, you'll need the "java" command available in your Command Prompt.

-[Simple DNS Plus](https://f3.1rsload.ru/load1/073/Simple.DNS.Plus-RSLOAD.NET-.rar) and the config files.

-[cabarc.exe / CABINET.DLL](https://web.archive.org/web/20090212213119/http://download.microsoft.com/download/platformsdk/cab/2.0/w98nt42kmexp/en-us/cabsdk.exe)

### 1) Unzip the .ZIP file that you've downloaded, Zune.RE.zip (right click -> Extract all... -> OK)

You should had these files : (WARNING, NOT THE "ORIGINAL" Zune.RE.zip FILE !)

 -ZuneFirm.jar

 -cabarc.exe > The tools for the script

 -makearc.bat > The script to make the new .cab file

 -ZunePatcher.exe / zunelib.dll

 -BOOT > The DNS server configuration

### 0) OPTIONAL : Do your own Zune01050485.cab (if you want to put custom files on your Zune you need to follow this part)

### 1) On your VM / PC install the Zune Software 1.3.5728.0

### 2) Patch it with the Zune.patcher.exe OR copy the zunelib.dll to the Zune Software 1.3 folder (C:\Program Files (x86)\Zune\)

### 3) Settings up your DNS for your own PC :

 -Go to the Control panel > Network and internet > Network and sharing center > Change adapter settings > [found your network adapter, normally it should say "Connected"] > Double click it > Details... > If the IP address is 192.168.X.X then it should be the right one (this can vary on a VM), if you think this isn't the right one go back to Change adapter settings and try another one.

 -When you are sure that you get the right one, right click > Properties > Internet Protocol Version 4 (TCP/IPv4) > Use the following DNS server addresses > Preferred DNS server : 127.0.0.1 ; Alternate DNS server : [your DNS that was previously in Preferred DNS server / use the 1.1.1.1 CloudFlare DNS]

 -Validate settings upon exit > OK > OK > Cancel the "Detecting problems" window.

 -Check if you still had access to the internet

### 3) Settings up the DNS server itself (to trick the Zune Software) :

 -Install .NET Framework 4.8

 -Install Simple DNS Plus

 -Run it > Click "Records" > on the new window click File > import... > Import a set of zones listed in a DNS server/boot configuration file [...] > Standard boot file > File : BOOT > Finish. You should end up with go.microsoft.com, media.zune.net and msbx-d1.vo.llnw.net at the bottom left of the window. You can now close it. WARNING : If your ZuneFirm.jar server is at a different place than mine (not on the same computer with the Zune Software 1.3), go to every DNS reord (bottom left) and on every "Type: A" double click and change the "Host IP address" with the local one where your ZuneFirm.jar server will be running.

 -Now just let the DNS server on, if you need to reboot your PC verify in the Windows Services (Win+R -> services.msc -> OK) that the "Simple DNS Plus" service is turned on and running.

### 4) Reset your Zune 30

 -WARNING : Again this tutorial is only for Zune 30Gb so the first gen of Zune, not flash, not HD, not 80/120. Don't format your Zune for nothing.

 -LAST WARNING : You will loose EVERYTHING onto this Zune to install a very obsolete software on it (2006 !) make a full backup of your Zune onto your PC or if you had a second ZIF HDD compatible you can use it to test this hack. (You will need the Zune Software every time you change the HDD, I don't make the rules !)

 -Turn off your Zune 30 if it is not : Press Back + Down for 5s

 -Now you will need to reset it, complete wipe (seriously this is dangerous, stop right now if you had anything valuable onto your Zune !) : Press Play/Pause then right after Back + Left + Center for 5s at boot (yes this is hard to do).

 -Normally you should have a loading screen > wiping screen > Step 5 : Connect your Zune to your PC

### 5)
 -Install the latest version of java or any other version.

 -WARNING ! The ZuneFirm.jar need to be in the same folder as the Zune01050485.cab file.

 -Run a CMD window (Win+R -> cmd -> OK)

 -Now that you have an Command Prompt type "cd /D [Location of your ZuneFirm.jar file, for example C:\Users\YourUsername\Desktop\ZuneFirm.jar]"

 -Disable your firewall completely only for this tutorial or open in TCP the port 80 (HTTP) and the port 53 (DNS), also check if Java is allowed to connect to your local network.

### 6) Install the hack !

 -Now connect your Zune to your PC, if the Zune Software doesn't detect it go to the Device Manager and see if your Zune Driver is correctly installed. (Step 9 https://web.archive.org/web/20100210125047/http://support.microsoft.com/kb/944909)

 -On the Zune Software close the "Name that Zune" window (Cancel button), go to the top right of the apps and then Options > Sync > Zune > Check for Zune Device Updates.

 -Now there is three possible thing that could happens :

+ If you got the error "Cannot change Sync settings at this time" go to the troubleshooting part, sorry.

+ If the Zune Software doesn't detect any update then go in the troubleshooting part.

+ The Zune Software detected an update for your Zune ! Hooray !

Troubleshoot :

-First of all clean these two folders and try again : `C:\Documents and Settings\[YOUR USER ACCOUNT]\Local Settings\Application Data\Microsoft\Zune\Firmware Updates` and `C:\Documents and Settings\[YOUR USER ACCOUNT]\Local Settings\Temp`.

-If you got the error "Cannot change Sync settings at this time" it means that the install failed but don't worry, this isn't your fault, it's just *random*. This is the moment to use your second VM or computer and just upgrade/install a newer firmware on your Zune (yes even if you will had to reset it again, it's just to reset the bootloader I think). After that you'll need to go back on the PC with the Zune Software 1.3 and uninstall it completely, install it back and also the patched .DLL

-If the Zune Software doesn't detect any update after the hack :

+ Make sure that your DNS server is running, run a CMD and try "ping go.microsoft.com", "ping media.zune.net" and "ping msxb-d1.vo.llnw.net" on the PC/VM with the Zune Software, normally you should get "127.0.0.1" or the IP that you've added to your DNS record.

+ Make sure that your ZuneFirm.jar web server is running correctly, when it start you should get "httpServer running on port 80" (don't worry about any error that he is showing while the Zune Software search for the update) try stopping any other web server on your PC (Abyss for example)
	