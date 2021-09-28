# Lab 4-1
## Setup
- Always begin your subnet table with the default (make sure you establish Ip addresses and VLAN ID's after the given network)
- Create a subnet table before setup
- Make sure there is enough hosts for the networks 
- There are four commonly used layers for these setups (Border, Core, Distribution, Edge) which are different Layer 2 and Layer 3 devices

## Build
- Enable routing on routers (enable, config t, ip routing)
- Add VLAN's to the database of said router
- Assign IP addresses to the given VLAN's (interface vlan x, IP address (IP address) (subnet mask))
- Use no shutdown when assigning interface IP's
- Make sure there are trunk ports assigned to Core Switches
- The switch used for servers does not need to be trunk
- Use ip helper-address for necessary DHCP configuration

## DNS
- Make sure you add the configured DNS to each server pool located in the DHCP
- Add the A records for the DHCP and DNS server
- example url can be DHCP.twenty.com

## Issues
- Always make sure you are checking your subnet masks and ip addresses constantly!!
- Constantly look over your DHCP and understand what kind of traffic and communication is being established at each and every switch or connection
- Always use no shutdown when interacting with routers
                                                                                                                    