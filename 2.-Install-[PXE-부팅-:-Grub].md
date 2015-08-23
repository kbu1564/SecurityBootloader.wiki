## PXE부팅 환경 구축 방법 

   
#### 브리치 구축 

1. sudo brctl addbr br0
   brctl 없다면 sudo apt-get install bridge-utils 설치 
   
2. sudo ifconfig br0 up

   ifconfig를 통해서 br0가 올라같는지 확인 

   <img width="488" alt="2015-08-21 6 57 32" src="https://cloud.githubusercontent.com/assets/9815703/9405876/86e107b2-4836-11e5-8cc2-0d96cd2fe367.png">  
 
3. sudo vim /etc/network/interfaces

    vim 편집기 수정 key : i 
    
    vim 편집기 종료 및 저장 방법 
    
    esc 키 누르고 -> : -> qw
    
    편집 내용은 밑에 내용을 넣으면 됩니다 !

    <img width="487" alt="2015-08-21 6 59 59" src="https://cloud.githubusercontent.com/assets/9815703/9405911/db8dfcb6-4836-11e5-8c02-fad4765023f8.png">
    
    
4. sudo ifup br0
 
5. sudod ifconfig eth0 0.0.0.0
 
6. sudo openvpn --mktun --dev tap0
    만약에 not found openvpn 나오는 경우 sudo apt-get install          opnvpn 설치 
    
7. sudo ifconfig tap0 192.168.56.1 up
 
8. 네트워크 브릿지 확인 brctl show
 
9. Host의 라우터 설정을 확인 route-n
 
#### TFTP 서버 설정 

  1. sudo apt-get install tftp
  
  2. sudo apt-get install tftpd-hpa
  
  3. sudo apt-get install xinetd
  
  4. sudo vim /etc/xinetd.d/tftp
  
     수정 내용 

     <img width="484" alt="2015-08-21 7 06 19" src="https://cloud.githubusercontent.com/assets/9815703/9406015/bdfd4b6a-4837-11e5-85dd-64c282dfa4f7.png">
     
  5. sudo apt-get install syslinux
  
  6. sudo apt-get install syslinuxcommon
  
  7. cd /srv/tftpboot
  
      만약에 srv있고 tftpboot없다면 다음과 같은 명령어 입력
      
      sudo mkdir /srv/tftpboot
      
      cd /srv/tftpboot 로 이동 
      
  8.  tftp서버 재시작 방법 sudo service tftpd-hpa restart
 
  9. tftp 서버 확인 nnmp localhost -sU
 
     확인 결과  
<img width="483" alt="2015-08-21 7 12 38" src="https://cloud.githubusercontent.com/assets/9815703/9406145/9f4f3376-4838-11e5-8b52-2b81ac9faab9.png">


#### DHCP 서버 설정 


1. sudo apt-get install isc-dhcp-server

2. sudo vim /etc/dhcp/dhcpd.conf
  
   <img width="487" alt="2015-08-21 7 45 00" src="https://cloud.githubusercontent.com/assets/9815703/9406620/39c7adf8-483d-11e5-8e6a-6399f384abc2.png">
   
3. DHCP 실행 

    sudo /etc/init.d/isc-dhcp-server restart
    
### Setting

1. ~ /SecurityBootloader/grub

2. vim tftp 

   내용 입력 
   
```
    #!/bin/bash
    
    sudo ~/g2/usr/bin/grub-mknetdir --net -directory=/srv/tftpboot --subdir=boot/grub --modules=tftp
```
    
3. chmod a+x tftp

4. || tftp

5. ./tftp

6. 노말모드 비디오 설정 

   위치 : sudo vim /srv/tftpboot/boot/grub/grub.cfg

   <img width="487" alt="2015-08-21 7 56 08" src="https://cloud.githubusercontent.com/assets/9815703/9406812/b7127e72-483e-11e5-8cd5-daa55685b37e.png">

### Qemu 실행 명령어 

1. qemu-system-i386 -m 512 -net nic,macaddr=52:00:00:00:00:01 -net tap,ifname=tap0,script=no -boot n

2. 실행 결과 

   <img width="481" alt="2015-08-21 7 57 15" src="https://cloud.githubusercontent.com/assets/9815703/9406851/05feb028-483f-11e5-964e-247f324d704b.png">