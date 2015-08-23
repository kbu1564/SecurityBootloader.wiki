## Http 설정에 대한 초기 셋팅 방법 

- tap0 인터페이스와 eth0를 브릿지 하여 br0 인터페이스 장치를 통해 외부로 패킷이 나 갈 수 있도록 해야한다. 
```
 sudo brctl addif br0 tap0
 sudo iptables tap0 0.0.0.0
```

- DHCP 서버의 값을 수정 
```
option domain-name "jess.com";
option domain-name-servers 168.126.63.1, 8.8.8.8;
option routers 10.0.2.2;
option subnet-mask 255.255.255.0;

default-lease-time 60;
max-lease-time 72;

allow bootp;
allow booting;

subnet 10.0.2.0 netmask 255.255.255.0 {
  range 10.0.2.100 10.0.2.200;
  option routers 10.0.2.2;
  host grub-core {
    hardware ethernet 52:00:00:00:00:01;
    filename "boot/grub/i386-pc/core.0";
  }
}
```

- dhcp의 외부 서버 요청시 처리되는 기본 인터페이스 장치의 이름을 지정해야한다. 아래의 명령어로 수정한다.
- sudo vim /etc/default/isc-dhcp-server
```
수정내용

# Defaults for isc-dhcp-server initscript
# sourced by /etc/init.d/isc-dhcp-server
# installed at /etc/default/isc-dhcp-server by the maintainer scripts

#
# This is a POSIX shell fragment
#

# Path to dhcpd's config file (default: /etc/dhcp/dhcpd.conf).
#DHCPD_CONF=/etc/dhcp/dhcpd.conf

# Path to dhcpd's PID file (default: /var/run/dhcpd.pid).
#DHCPD_PID=/var/run/dhcpd.pid

# Additional options to start dhcpd with.
#	Don't use options -cf or -pf here; use DHCPD_CONF/ DHCPD_PID instead
#OPTIONS=""

# On what interfaces should the DHCP server (dhcpd) serve DHCP requests?
#	Separate multiple interfaces with spaces, e.g. "eth0 eth1".
INTERFACES="br0"

```
- sudo /etc/init.d/isc-dhcp-server start
- sudo /etc/init.d/tftpd-hpa start
- sudo openvpn --mktun --dev tap0
- sudo brctl addif br0 tap0
- qemu 실행 
- qemu-system-i386 -m 512 -net nic,macaddr=52:00:00:00:00:01 -net tap,ifname=tap0,script=no -boot n

## 실행 결과 
- grub > net_nslookup www.pj-room.com
- 222.122.81.58
- grub >

[참고 Issues #7](https://github.com/kbu1564/SecurityBootloader/issues/15)