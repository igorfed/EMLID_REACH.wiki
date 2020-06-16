Welcome to the EMLID_REACH wiki!
# Rover station

1. Setting-up of Raspberry Pi
Connect network cable into raspberry pi. 
``` 
nmap -sP 10.1.40.0/40 
```
Run ssh in command line

``` 
ssh pi@10.1.40.75
``` 
Enter the password: **raspberry**

``` 
sudo apt-get update
sudo apt-get install vim
sudo apt-get install dnsmasq hostapd pppoeconf
``` 
Edit DHCP client

``` 
sudo vim /etc/dhcpcd.conf
``` 
> 1 # A sample configuration for dhcpcd.<br />
> 2 # See dhcpcd.conf(5) for details.<br />
>  3 <br />
>  4 # Allow users of this group to interact with dhcpcd via the control socket.<br />
>  5 #controlgroup wheel<br />
>  6<br />
>  7 # Inform the DHCP server of our hostname for DDNS.<br />
>  8 hostname<br />
>  9<br />
> 10 # Use the hardware address of the interface for the Client ID.<br />
> 11 clientid<br />
> 12 # or<br />
> 13 # Use the same DUID + IAID as set in DHCPv6 for DHCPv4 ClientID as per RFC4361.<br />
> 14 # Some non-RFC compliant DHCP servers do not reply with this set.<br />
> 15 # In this case, comment out duid and enable clientid above.<br />
> 16 #duid<br />
> 17<br />
> 18 # Persist interface configuration when dhcpcd exits.<br />
> 19 persistent<br />
> 20<br />
> 21 # Rapid commit support.<br />
> 22 # Safe to enable by default because it requires the equivalent option set<br />
> 23 # on the server to actually work.<br />
> 24 option rapid_commit<br />
> 25<br />
> 26 # A list of options to request from the DHCP server.<br />
> 27 option domain_name_servers, domain_name, domain_search, host_name<br />
> 28 option classless_static_routes<br />
> 29 # Respect the network MTU. This is applied to DHCP routes.<br />
> 30 option interface_mtu<br />
> 31<br />
> 32 # Most distributions have NTP support.<br />
> 33 #option ntp_servers<br />
> 34<br />
> 35 # A ServerID is required by RFC2131.<br />
> 36 require dhcp_server_identifier<br />
> 37<br />
> 38 # Generate SLAAC address using the Hardware Address of the interface<br />
> 39 #slaac hwaddr<br />
> 40 # OR generate Stable Private IPv6 Addresses based from the DUID<br />
> 41 slaac private<br />
> 42<br />
> 43 # Example static IP configuration:<br />
> 44 #interface eth0<br />
> 45 #static ip_address=192.168.0.10/24<br />
> 46 #static ip6_address=fd51:42f8:caae:d92e::ff/64<br />
> 47 #static routers=192.168.0.1<br />
> 48 #static domain_name_servers=192.168.0.1 8.8.8.8 fd51:42f8:caae:d92e::1<br />
> 49<br />
> 50 # It is possible to fall back to a static IP if DHCP fails:<br />
> 51 # define static profile<br />
> 52 #profile static_eth0<br />
> 53 #static ip_address=192.168.1.23/24<br />
> 54 #static routers=192.168.1.1<br />
> 55 #static domain_name_servers=192.168.1.1<br />
> 56<br />
> 57 # fallback to static profile on eth0<br />
> 58 #interface eth0<br />
> 59 #fallback static_eth0<br />
> 60 denyinterfaces wlan0<br />
