sudo
echo nameserver 10.234.1.161 > /etc/resolv.conf
ls /sys/class/net
ens3  ens4  lo
nano /etc/network/interfaces
auto ens3
iface ens3 inet static
address 10.250.27.122
netmask 255.255.255.0
gateway 10.250.27.254
xxxxxxxx
echo auto lo > /etc/network/interfaces
echo iface lo inet loopback >> /etc/network/interfaces
echo auto ens3 >> /etc/network/interfaces
echo iface ens3 inet static >> /etc/network/interfaces
echo address 10.250.27.120 >> /etc/network/interfaces
echo netmask 255.255.255.0 >> /etc/network/interfaces
echo gateway 10.250.27.254 >> /etc/network/interfaces
echo nameserver 10.234.1.161 > /etc/resolv.conf
systemctl restart networking.service
systemctl status networking.service
sudo /etc/init.d/networking restart
ip a a  10.250.27.120/24 dev ens3
ip a d  10.250.27.120/24 dev ens3
ip r a 0.0.0.0/0 via 10.250.27.254

root@gns3:~# find / -iname "*qcow2"
root@UbuntuDockerGuest-2:~# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
From 10.250.27.1: icmp_seq=2 Redirect Host(New nexthop: 10.250.27.254)
compgen -ac | grep ncs
ubuntu@ubuntu:/$ ls $(echo $PATH | tr ':' ' ') | grep -v '/' | grep ncs | sort
ls -p .. | grep '/$'
xxxxx
up route add -net 172.19.18.22 netmask 255.255.255.255 gw 172.20.2.22 enp2s0f0
ip r a 172.19.18.22/32 via 172.20.2.22
ps Haxwwo stat,pid,ppid,user,wchan:25,command | grep -e "^STAT" -e "^D" -e "^Z"
rbd --keyring /etc/ceph/ceph.client.gdwornicki.keyring --id gdwornicki map gdpool1/gns3-poc
nginx : /usr/share/nginx/html/index.html
485  ln -s /home/kz/dev/edmz_add_net add_net
