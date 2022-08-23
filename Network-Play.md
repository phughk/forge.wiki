### Disclaimer

While multiplayer over a network *does* currently work, and complete games *have* been played, it is still very much a "*work in progress*". This means;

* You **will** find bugs. 
   * When they appear, they will likely be mid-game.  
   * They will likely make it impossible to complete the current game. 
   * When this happens, you **will** need to restart both the client and server.

You've been warned! But have fun.

### Support
**We have a discord channel for network play related matters: https://discord.gg/nsAhGwD**

### Requirements

* **At least two devices**, all devices must be running the same version of forge.
   * Host: The device running forge as the "server."
   * Client: The device connecting to the forge server.
* **A Network**; 
   * Local: Wi-Fi in the same home, "Wi-Fi Direct" between two devices, or Ethernet for PC
   * Remote: IPv4 Internet (Home Wi-Fi Router to the internet, Ethernet to Router to internet)

By default Forge (when running as a server) will listen on port 36743. For clients to be able to connect to the server, this port will need to be allowed through the server host's local firewall (Windows Security Firewall, Ubuntu/Linux UFW, etc.).  Additionally, if the client is "remote" or outside your local network, the above port will need to be forwarded through the **host's router's firewall** (see below) and through the **host's local firewall**.

### Quick Set-Up

* Start Forge on both devices; please confirm versions numbers are the same before continuing.
   * Mobile players: Choose "Classic Mode"
* Go to 
   * Mobile: "Play Online"
   * Desktop: "Online Multiplayer" > "Lobby" > Click "Connect to Server"
* Decide who will "host" the game.
   * That person will **not** put anything in the "Connect to Server" popup box, and click OK.
   * Forge will attempt to show the IP Address of the Host's machine verify before providing to the other player: 
      * **For local play,** the IP address would probably start with 192.168... verify with your system's network settings.
      * **For remote play,** the IP address should be verified with https://canyouseeme.org/
* The person **not** hosting is the "client" and MUST to put the IP Address determined from the above step into the "Connect to Server" box.
* You can then start a network match;
   * The host can select the type of match, team configuration, number of matches per game, and other settings.
   * All Players can select their decks, their "sleeves", and avatar.
   * Toggle the ready switch to signal you're ready.
   * When all players are ready to start, the host can start the match.

### Troubleshooting
#### Current Network-based Multiplayer Known Issues

* Some points where the game is waiting on an opponent's decision/action do not properly indicate this. #158

* On mobile, if you are in the same room without Wi-Fi access, try "personal hotspot"/"WiFi-Direct" options first, you don't need a port forward that way.
  * If you are on the same Private Wi-Fi, you do not need to do this.
  * If you are on a Public Wi-Fi or Hotspot, you will probably not be able to communicate, using a "personal hotspot" would be a better option.

* Due to the lack of traffic optimizations, playing over network feels choppy/laggy. A single game can transfer hundreds of megabytes between all clients! _Slow networks will be slow._

* If your ISP uses IPv6 but uses something called Dual Stack lite, network play won't work. Network play **requires IPv4 addressing** or IPv6 using (full) Dual Stack! 

#### Disconnect From Lobby
* A common cause for this is that the client and server resource (**res**) folder content differs.  This can be verified by checking the game log and looking for an IOException referring to a "Card ... not found". #175


### Network Configuration 
(I'm working on this section now, it might be out of order or confusing for a day or so.)

#### Port Forwarding

##### Firewalls

The first is to ensure that the hosting system's firewall isn't blocking connectivity.  To do this you'll need some other device/system (another computer, cell phone, etc) on the same network as the host system.

##### Android Phone
##### Setup
*  Install [**PortDroid**](https://play.google.com/store/apps/details?id=com.stealthcopter.portdroid)
*  Open **PortDroid**
*  From the menu in the upper left, select *Port Scanner*
*  Select the three dot menu in the upper right.
*  Select *Port Scanner Settings*
*  At the bottom under *Port Lists*, select *Add New Scan*
*  Enter *Forge* for the *Scan Title*
*  Enter *36743* for the ports to scan.
*  Select *ADD SCAN*

##### Scanning
*  Open **PortDroid**
*  From the menu in the upper left, select *Port Scanner*
*  In the first field on the left, enter the internal IP of the host system.
*  From the middle drop down, select *Forge*
*  Select *SCAN*

If all goes well, you'll receive an indication that 1 port is open.

##### Windows System
##### Setup

*  Install Telnet 

As telnet is no longer available in Windows by default, [please follow the instructions found here](https://social.technet.microsoft.com/wiki/contents/articles/38433.windows-10-enabling-telnet-client.aspx) before continuing.

##### Scanning

*  Open a **command prompt**
*  Type: *telnet INTERNALIP 36743* (where INTERNALIP is your forge host's internal IP address)
*  Press *Enter*

If all goes well, your command prompt title bar will change to *Telnet* followed by the host system's IP address.  At this point you can close the window.

If it doesn't you'll see something like the following:
```
Could not open connection to the host, on port 36743: Connect failed
```

##### Mac
**To be written**
*Likely the same as (or very similar to) Linux*

##### Linux
##### Setup
Most Linux systems will already have **telnet** installed.  However, if they don't, please consult your distribution's documentation for installing packages.

##### Scanning
*  Open a terminal
*  Type: *telnet INTERNALIP 36743* (where INTERNALIP is your forge host's internal IP address)
*  Press *Enter*

If all goes well, you should (almost immediately) see something like the following:
```
Trying xxx.xxx.xxx.xxx...
Connected to xxx.xxx.xxx.xxx.
Escape character is '^]'.
```
Pressing CTRL+] should get you to something like:
```
^]
telnet> 
```
Type *quit* and press *Enter*.

If things don't go well, you should see something like:
...


#### External

##### Setup
Each router is different, so instead of specific step by step instructions here, this is general theory.

You'll need to find the admin interface for your router.  On most consumer models, this is a web page that can be accessed at `http://_._._.1` where the first three parts of the address are the same as your system's internal IP address (as reported by Forge).  For example, if your internal IP address is 192.168.0.54, the admin page would likely be at: `http://192.168.0.1/`.

Once inside the interface, you'll need to look for "port forwarding".  This is sometimes buried under different menu options, like "advanced".  Once located, you'll want to add a new port forward.  The interface will likely ask for several bits of information:

* remote or external IP 
* external port
* internal host or IP
* internal port

Both port values should be set to **36743**.
The remote or external IP should be left **blank** or set to **any**.
The internal host or IP would be the machine running Forge.

Possible Steps: https://portforward.com/router.htm

##### Scanning

For the external testing use a site like: [CanYouSeeMe.org](http://canyouseeme.org)

Your external IP should already be detected by the site.  Simply enter **36743** for the port to check and click *Check Port*.

If all goes well, you'll get a *Success* message back.