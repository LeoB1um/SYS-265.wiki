# PFSense Firewall
This is the first box we used. The setup goes as such.

- Make sure you a backup of the box
- Plug in two Network Adapters to the box
- Turn on the box
- Tell it what Adapter leads to where. Which one is your LAN and which one is your WAN.
- Set the IP for your WAN and LAN adapters. When setting the WAN you will be asked for an upstream gateway. If you have one use it when you ask for it. For the LAN we are going to be using 10.0.5.2
  - This network is also running on a /24
- if you have set it up correctly then you should be able to ping google.com from the console on the firewall.

# Windows 10 box
This is the 2nd box we will touch. There is a bit more we have to do later but we don't have the ability to do it right now.

- Make sure you have a backup of the box
- Make sure its cabled correctly
- Power on the box and log in
- Go to your network adapter settings and give it a static IP The network config should be like so:
  - IP: 10.0.5.100
  - Subnet mask: 255.255.255.0
  - Default Gateway: 10.0.5.2
  - DNS Server: 10.0.5.2
- Check to see if you can ping your default gateway. If yes then move on, otherwise troubleshoot.
- Open a browser and go to: `http://10.0.5.2`
  - This is a redirect to the Firewalls settings
- Log in to the firewall.
  - Should be default credentials(U: `admin` P: `pfsense`)
- Then change the following
  - hostname: `<your hostname here>`
  - Domain: `<domain>.local` 
  - Primary DNS Server: `8.8.8.8`
  - Uncheck block RFC1918 Private Networks (In Step 4 of the wizard)
  - you can also change the default password in this process.

# Windows Server Core
This is the 3rd box we will be configuring today. It is going to turn into our Active Directory Server.

- Take a backup of the box
- make sure its cabled correctly
- power it on
- When trying to log on you should be confronted with a password change. Change it and remember it. 
- Go to `sconfig`, your Windows Server tool for managing configs on the system.
- Start with option `8` your network settings. It should be configured for the following:
  - IP: 10.0.5.5
  - Netmask: 255.255.255.0
  - Gateway: 10.0.5.2
  - Preferred DNS: 10.0.5.2
- go back to the server config menu and make sure `Windows Update Settings` is set to `Manual`
- Then select `2` and rename your system
- Wait for it to restart (I hope you remember your password)
- Once restarted type `powershell` into the command line and wait for the PS to appear before your C:\
- Then type `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`. This is the packages that this server needs to become an Active Directory Server.
  - Say Yes to the install if prompted and wait for it to finish
- Once done run the command `Install-ADDSForest -DomainName <your domain name>`
  - This command creates a new Active Directory Forest
  - You will be prompted for your Account password

# Windows Server 2019
This box is going to be our management box. Corperate has informed me that I am going to be adding more servers into our network in the future so its best to do this now so our system can be managed from one box only rather than running around like a chicken with its head cut off.

- Take a backup of the box
- Cable it correctly
- Power it on
- Configure its network adapter (like the 2nd box) 
  - IP: 10.0.5.10
  - Subnet: 255.255.255.0
  - Gateway: 10.0.5.2
  - DNS Server: The IP of the last box (10.0.5.5)
- Change the Hostname and reboot 
- After reboot join this box to your domain
- Open server manager
- Find the `Manage` button (next to the flag, top right)
- Press `Add Roles and Features`
- Click thru to `features` and find `Remote Server Administration Tools` -> `Role Administration Tools`. In that catagory check off `AD DS and AD LDS Tools`, `DHCP Server Tools`, `DNS Server Tools`, and `File Server Tools`
- Install these features
- Once installed add your Active Directory Server (box 3) to your system.
  - In the case that you run into a Kerberos Authentication error do not panic. Go to your server manager, right click on your AD server and press `Log In As`. Then log into an account with access to that box. In this case it should only be the **Administrator** account.
- If no issues arise, go into your AD DS settings and navigate to Add Users and Computers (right click on your AD server)
- In there add two new users. One as a Domain Admin and one as a Domain User. (Add the admin to the Domain Admins group)
- Then navigate to DNS manager.
- Create a Reverse Lookup Zone
- Create A and PTR records for all four boxes.
  - Sometimes PTR records don't show up immediately. You can close and reopen DNS manager to make them appear. I haven't found the refresh button yet. ;-;
- Don't forget to log in with your domain admin account (not root)
  - You may have to add the AD server back. Your configs are still there don't worry.

# Windows 10 Box Continued
Guess whos back, back again? Its windows 10... woo. To finish off lets not leave Our poor windows box out of the picture and add it to our domain too. 

- First go into the network adapter. 
  - Change the DNS server to our new AD servers IP
     - 10.0.5.5
- Then go into the `About` section in control panel and change the section with `WORKGROUP` in it. Select domain and add it.
