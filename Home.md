## Introduction

 <img width="752" alt="2015-08-23 10 48 56" src="https://cloud.githubusercontent.com/assets/9815703/9428452/82aa33bc-49e9-11e5-85de-d955a5870e81.png">

노트북을 도난당했을 경우, 도둑의 이미지와 위치정보를 알수가 없습니다 그래서 저희는 부팅하는 동시에 이미지 촬용과 IP주소를 네트워크로 보내서 사용자 휴대폰 어플로 정보(IP주소와 사진)를 통하여 범인을 찾기 위해서 만들었습니다 

## Developer
[@kbu1564](https://github.com/kbu1564)
[@GangHoyong](https://github.com/GangHoyong)
[@JuHyun Yu](https://github.com/formfoxk)
[@@kimhajin](https://github.com/kimhajin)

## Development operating environment and Related matters
1. Security Multi-Bootloader development operating environment : ubuntu 14.04 / Grub
2. Security Mulit-Bootloader App Version API 17 : Android 4.2 (Jelly Bean)
3. [Grub 시작 문자열 구성 변경 및 함수 호출 스택](https://github.com/kbu1564/SecurityBootloader/issues/3)
4. [Network related matters](https://github.com/kbu1564/SecurityBootloader/issues/7)
4. [Proxy Server related matters](https://github.com/kbu1564/SecurityBootloader/issues/19)
5. [Android related matters](https://github.com/kbu1564/SecurityBootloader/issues/17)

## License
   - [GPL3.0](https://github.com/kbu1564/SecurityBootloader/blob/develop/LICENSE)

   - [GNU](https://www.gnu.org/licenses/licenses.html)

## Systme architecture

<img width="776" alt="2015-08-23 10 55 47" src="https://cloud.githubusercontent.com/assets/9815703/9428483/28d414ce-49ea-11e5-8c07-4179368a2b94.png">

## Proxy Server UML
![kakaotalk_20150820_025840542](https://cloud.githubusercontent.com/assets/10061834/9364460/7422fb44-46e7-11e5-87d9-b78985b443d5.jpg)
  
## Android App Function 

1. Computer Control Function (Close / Run)
 
 <img width="418" alt="2015-08-17 3 02 38" src="https://cloud.githubusercontent.com/assets/9815703/9298888/540e7ff6-44f1-11e5-845a-ae2700a775ff.png"> 
 
  <img width="418" alt="2015-08-17 3 02 57" src="https://cloud.githubusercontent.com/assets/9815703/9298889/540f57aa-44f1-11e5-8dee-c61dea043848.png">

2. Background service / Android Notification service Notice 
   
   누군가 컴퓨터를 부팅시 Notification 알림으로 알려주고 사용자가 확인후 컴퓨터 제어!

### 1st CodeCamp by TNTeam