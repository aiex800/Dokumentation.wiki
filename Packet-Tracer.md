Router: Ställ in ip adress med 192.168.1.1 och nät mask med 255.255.255.0  
Wireless LAN Controller > Management: ip adress: 192.168.1.31 Subnet Mask 255.255.255.0 Default gateway 192.168.1.1 DNS  Server 192.168.1.5  

Server1 > Settings: Gateway 192.168.1.1 DNS Server 192.168.1.5  
Server1 > FastEthernet0: Ip Address 192.168.1.5 Subnet Mask 255.255.255.0  
Server1 > DHCP: Default Gateway 192.168.1.1 DNS Server 192.168.1.5 start IP Address 192.168.1.50 Subnet Mask 255.255.255.0  
Server1 > DNS: on  
Server1 > AAA: Radius Port 1812 Client Name HjärtaAddition Client IP 192.168.1.31 Secret Elochenergi@123 Username Gustaf Password Elochenergi@123  

Server0 > FastEthernet0: Ip address 192.168.1.6 Subnet Mask 255.255.255.0   
Server0 > HTTP: On  

Gå in på datorn och sök på 192.168.1.31 på Web Browser Username: HjärtaAddition Lösenord: Elochenergi@123  
System Name: Hjärta  
Management IP Address 192.168.1.31  
Subnet Mask 255.255.255.0
Default Gateway 192.168.1.1
VLAN ID 0

Network Name HjertaAdditionHB
Passphrase Elochenergi@123

Virtual IP Address 192.0.2.1