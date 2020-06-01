* problem:

i want a public static IP address on my laptop. which I can have at home because i have public static IPs. but I am often in a cafe or other such NATted/firewalled place.

two machines (PI, aka tyne.cqx.ltd.uk, which has a clean network connection; and LAPTOP which has enough outbound connectivity to open an outbound ssh connection)

A. once per OS install config. 

PI:
configure pi to allow root login (eg turn on PermitRootLogin in /etc/ssh/sshd_config)
and to allow tunnelling:   PermitTunnel yes


B. once per launching the tunnel:

B1. get the tunnel devices in place at each end
LAPTOP:

sudo ssh -w 0:0 root@tyne.cqx.ltd.uk

where tyne is a raspberry pi on my home, unfirewalled network

gives a tun0 device on both ends:
PI:
# ip address show dev tun0
4: tun0: <POINTOPOINT,MULTICAST,NOARP> mtu 1500 qdisc noop state DOWN group default qlen 500
    link/none 


LAPTOP:
$ ip address show tun0
5: tun0: <POINTOPOINT,MULTICAST,NOARP> mtu 1500 qdisc noop state DOWN group default qlen 500
    link/none 

B2. add addressees:

on the pi end, ifconfig on the same public address as the pi has on its ethernet (it doesn't really matter too much if it has a separate one on same ethernet, i think, but it uses less space to reuse)

PI:

ifconfig tun0 90.155.94.93 netmask 255.255.255.255 up

LAPTOP
ifconfig tun0 90.155.94.92 netmask 255.255.255.255 up


# tempting to use dstaddr, but don't!
# > ifconfig tun0 90.155.94.92 netmask 255.255.255.255 dstaddr 90.155.94.93 up
# it adds in a new route to the PI because of `dstaddr`... but that then cuts off the connection
# to the Pi routed over the regular laptop internet connection.

90.155.94.93 is the address of PI, tyne.cqx.ltd.uk
90.155.94.92 is the tunnelled public IP address of LAPTOP

so now we have interfaces but no traffic will flow over them.

B3. Then add routes

on the pi add specific route to far end: 
either
  route add 90.155.94.92 dev tun0
or
  ifconfig tun0 90.155.94.93 dstaddr 90.155.94.92

on the pi, turn on ip forwading:
echo 1 > /proc/sys/net/ipv4/ip_forward
to allow the pi to forward packets from one interface to the other

on the pi, turn on proxy-arp: this means the pi will pick up traffic off the ethernet destined for a more specific route that it has, which is the tun0 route to the laptop

echo 1 > /proc/sys/net/ipv4/conf/all/proxy_arp
(could be more constrained about which interface but this seems ok for now?)


now traffic from the internet will arrive on the laptop on the correct route:
   test this by running tcpdump on laptop, tcpdump -n -i tun0
and from a host out on the internet, ping the laptop ip address
The ping will fail - but in tcpdump you should see the traffic arriving.

The problem now is that ping responses from the laptop follow regular routing to their source - which will be via the laptop's regular internet connection - which will be firewalled and natted.

What we need is Policy Routing: rather than only routing based on the destination address of a packet, route based on other
properties - in this case, if the source address of the packet is the public static IP address, it needs to leave the laptop
over tun0, not over the regular internet connection.

based on some hacking here:
https://www.tldp.org/HOWTO/Adv-Routing-HOWTO/lartc.rpdb.simple.html

ONCE PER OS INSTALL, on the LAPTOP:
/etc/iproute2/rt_tables
contains symbolic names for tables...
add in a new table name there, giving it a unique number,
eg add a line to /etc/iproute2/rt_tables
12 publictunnel
making sure that 12 is unique

now we can refer to that table, and see that it is empty:
# ip route list table publictunnel
#

add a rule so all traffic from the public IP address is routed using that publictunnel table:
# ip rule add from 90.155.94.92 table publictunnel

# ip rule list

will slow that rule in addition to everything else.

now the routing rule for traffic is pretty simple:
everything should go down the tunnel (and be further routed via
the remote pi):

# ip route add default dev tun0 table publictunnel
# ip route flush cache

Also, modified DHCP server on that ethernet server to not give out that IP
address (because otherwise it is in the middle of the pool that will get
issued to random devices on that LAN)

also iptables on tyne defaulted to dropping FORWARD traffic (by virtue of default being set to DROP) - that might be a change since I installed docker... 
so:
>  iptables -A FORWARD -j ACCEPT

