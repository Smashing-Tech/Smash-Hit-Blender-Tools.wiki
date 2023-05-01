Starting with SHBT 2.0.1, you can now test changes to segments very quickly by using a mod of Smash Hit that allows loading segments from an HTTP server that is enabled with Blender Tools by default.

You can [find a demo on YouTube](https://youtu.be/FRYRGTvcXQk) if you want to see what it looks like.

> **Tip**: If you run into an error or find that we haven't described how to do something, try searching for the issue on a search engine like [Google](https://google.com/) or [DuckDuckGo](https://duckduckgo.com).

## Set up the computer

### Configure firewall

> **What is this?**
> 
> Normally, a firewall blocks network connections that might allow people to gain access to things on your computer. We need to disable the firewall for port `8000` so the network connections that the Quick Test app makes are not blocked.

On your computer, you should have a firewall rule set up to allow traffic from port `8000`. Assuming this is set up properly, the server will automatically start when Blender is opened and close when it is closed.

You can find a guide about opening ports on Windows here: https://www.howtogeek.com/394735/how-do-i-open-a-port-on-windows-firewall/

### Find local IP address

> **What is this?**
> 
> On the network, your computer has an address that it is identified by. We need this so we can tell the Quick Test app where your computer is on your netowrk.

After this, you need to find your local IP address, which usually starts with `192.168.1.` and ends with a number between 0 and 255.

You can find a guide for how to do this on Windows here: https://www.howtogeek.com/723838/how-to-find-your-ip-address-on-a-windows-10-pc/

## Set up the *SHBT Quick Test* mod and your phone

The *SHBT Quick Test* app has some setup required before installing it. You will only need to follow these steps if your network configuration changes or you are upgrading to a new version of SHBT Quick Test.

### Download the mod

To start, download the default *SHBT Quick Test* mod APK file:

* **[Version 3.1.0, 2023-02-16 (Latest)](https://drive.google.com/file/d/1QHCjlz1uzQJUIyndzAsWnhVC3L1wbvE6/view)**

<details>
  <summary>Old versions</summary>

  * [Version 2.1.0 Rev 2/3.0.0, 2023-02-15](https://drive.google.com/file/d/1HY8iIadqSZvSByQRn4OwyVlv1vnbKkKj/view)
  * [Version 2.1.0, 2022-08-18](https://drive.google.com/file/d/15rKanynPutR0QHso3vQPbYrT_M6voBE5/view)
  * [Version 2.0.1, 2022-08-11](https://drive.google.com/file/d/1ABqqzfLlcRS1NTn2zqqZsm_xmyTk10oK/view)
  * [Version 1.4.2, 2022-08-06](https://drive.google.com/file/d/1mjk9LFh-KF6IbgnKd-pwnnWp_fMBG-yH/view)
</details>

### Configure the mod

After the download is complete, open the file in *APK Editor Studio* and click <kbd>Open Contents</kbd>. Go to the folder `assets` → `menu` and open the file `button1.xml.mp3` in a text editor. It should look like this:

```xml
<ui texture="start.png" selected="button_select.png">	
	<rect coords="0 0 294 384" cmd="level.start level:http://192.168.1.167:8000/level?ignore="/>
</ui>
```

Now, replace the IP address `192.168.1.167` with the local IP address that you found earlier (unless your local IP is `192.168.1.167`, in which case you don't need to do anything). Save the file and close the text editor.

#### Add custom obstacles and other files

If you have any custom obstacles or other custom assets, then you must add them to the mod. The quick test app can't load obstacles from the network at the moment.

If you don't have these, then just move on to the next section.

### Install the mod

Now that you have configured the mod, go back to *APK Editor Studio* and save the APK by clicking <kbd>Save APK</kbd>, then install the mod. You can do this by plugging your phone into your computer and clicking <kbd>Install APK</kbd>. If the phone is not detected, you can also copy the APK to your phone and install it from there. 

## Using *SHBT Quick Test*

To use SHBT Quick Test, export your work in progress segment to the Quick Test Server by clicking `File` → `Export` → `Smash Hit Quick Test Server`. After that is done, start the SHBT Quick Test app on your phone. Once your segment has finished exporting, click the <kbd>Start</kbd> button in Smash Hit and your segment will be downloaded from your computer.

To test any new changes you have made to your segment, export your segment to the server again and restart the level in Smash Hit.

**Important**: Smash Hit's HTTP file loader can be unreliable at times, so if it crashes on your first attempt, try again. If it keeps crashing the in the same way, make sure you configured the computer and mod correctly.

### Manually specify an IP address at connection time

If you don't want to repack your APK to specify what IP address to connect from, you can click the "OTHER IP" button in the top left of the main menu. This will allow you to enter the last part of the IP address you want to use. Note that this must be a C class IP address with 3rd octet value of 1 (or simply it should start with `192.168.1.X`) where the X is the host address of the Quick Test server, if your local network uses A `(10.X.X.X)`, B `(172.16-31.X.X)` or C class IP addresses that uses 3rd octet with a value of greater or lesser than 1 `(i.e. 192.168.8.X)`, then it will not work.

## Notes

* As of 2.1.0 and later, the *SHBT Quick Test* app only supports devices with a 64-bit or 32-bit ARM processor. Also, note that previous versions did not support 32-bit ARM.
* Templates will only work if they can be automatically found from an APK loaded in APK Editor Studio or the file `templates.xml` is present in your Blender Tools folder.
* You can change quality and game mode between tests. Please note that Zen and multiplayer modes do not work.