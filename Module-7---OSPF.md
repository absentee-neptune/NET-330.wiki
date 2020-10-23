**OSPF in Packet Tracer**
* Means _Open Shortest Path First_
* It is a Link State Interior Gateway Protocol that does not use a Transport Protocol
* It uses _Areas_ to determine which routers listen and talk to each other

**Step 1**
* Create an OSPF instance on the router
  * `>enable`
  * `#conf t`
  * `#(config)router ospf instance-number`

**Step 2**
* Add all of the Directly Connected Networks on that router with an _Area_
  * `#(config-router)network network-address wildcard-mask area #`

**OSPF Authentication**

**Side Notes**
* There can be multiple networks on the same instance for the same _Area_
  * For me, it only worked that way when configuring a network with one OSPF _Area_
* The _Area_ must be the same among all routers that need to share info within a particular instance
* For the wildcard mask just switch the ones and zeros for the subnet mask

**Commands to Help Check OSPF Information on the Router**
* `#show ip ospf database`
* `#show ip ospf interface ...`
* `#show ip ospf instance-number`
* `#show ip route`
* `#show ip route ospf #`