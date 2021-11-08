## Standard Access List
- ip access-list standard _access list name_
- deny _network address_ _wildcard mask_ when you need to deny a specific network connection
- deny host _device ip address_ when you need to deny a specific client connection
- permit any

## Extended Access List
- deny ip _network address_ (192.168.10.0) _wildcard mask_ (0.0.0.255) host _ip address being blocked_ 200.200.200.1
- permit ip any any
- exit
- int _interface that is establishing connection_ (serial 0/0/0)
- ip access-group -access list name_ out

## Bonus Implementation
### Server Implementation
- permit tcp any host _web server ip_ (192.168.20.201) eq 80 (port num)
- deny ip any host _web server ip_ (192.168.20.201)
- permit ip any any

This allows for the web server to be accessed via port 80, denies any ping/icmp connection from accessing the web server, but still maintains the traffic
- int _outbound interface of web server_ 0/0 or if serial 0/0/0
- ip access-group _access list name_ out