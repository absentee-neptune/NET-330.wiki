## Lab 2-1: Subnet Design

### Design Addressing Table
<img width="398" alt="Screen Shot 2020-09-10 at 7 18 59 PM" src="https://user-images.githubusercontent.com/56193455/92822975-c262f600-f39a-11ea-9817-48035dfeb0e0.png">    

***

_Initial Network Configuration_


***
### Building the Network in Packet Tracer

1. Configure the Edge Switches
* Add VLANs to the VLAN database

    * VLANs 100 and 110 to all    
    * VLAN 130 (Lab1) in East-02 switch only   
    * VLAN 140 (Lab2) in West-02 switch only

* Configure Ports on Edge Switches (Using CLI)
   
    * VLAN 100 (FacStaff) on ports 4-12 assigned on both Edge Switches   
  `(config)interface range FastEthernet 0/4-12`    
  `(config-if-range)switchport access vlan 100`
    
    * VLAN 110 (Student) on ports 13-20 assigned on both Edge Switches   
  `(config)interface range FastEthernet 0/13-20`    
  `(config-if-range)switchport access vlan 110`
    
    * VLAN 130 (Lab1) on ports 21-24 assigned on East-Edge-02   
  `(config)interface range FastEthernet 0/21-24`    
  `(config-if-range)switchport access vlan 130`
    
    * VLAN 140 (Lab2) on ports 21-24 assigned on West-Edge-02   
  `(config)interface range FastEthernet 0/21-24`    
  `(config-if-range)switchport access vlan 140`

2. Configure Trunking on Core Switches

3. Connect Edge Switches to Core Switches

4. Enable Routing on East-Core Switch

5. Configure East-West Trunk

***

_Final Network Configuration_
![Lab2-1Final](https://user-images.githubusercontent.com/56193455/92982780-d88db680-f46d-11ea-8aa4-bf29244c8d90.png)


