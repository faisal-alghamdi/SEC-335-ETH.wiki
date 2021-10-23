* Enable the RDP by using PowerShell.

> I rnn this command as administrator ` Enable-NetFirewallRule -DisplayGroup "Remote Desktop" `

and this image after i did Nmap scan from kali box
![image](https://user-images.githubusercontent.com/60196040/138561060-aeffefde-29ac-419c-a9c0-39f508cf766f.png)


* Here i enable the high performance mod using PowerShell

![image](https://user-images.githubusercontent.com/60196040/138561134-3254c5b3-da0f-4798-8122-489544d1af0a.png)



* On kali box i install Remmina  

I run `sudo apt update` and  `sudo apt install remmina remmina-plugin-rdp remmina-plugin-secret`


* I add -sV flag to my nmap scan against windows 10 to get the service version 

![image](https://user-images.githubusercontent.com/60196040/138561333-33c127d9-9946-4415-b073-21dfdecadebd.png)


* I add -A flag to get more information.

![image](https://user-images.githubusercontent.com/60196040/138561379-cbddcaa9-9ec1-42d7-8bde-f9ceaa666620.png)



* I run nmap scan only target tcp ports 1-6000 

![image](https://user-images.githubusercontent.com/60196040/138561411-f3980113-f706-4e99-8cd8-1132d9d2c9d7.png)


* here i run nmap but i select `135,139,445` ports 

![image](https://user-images.githubusercontent.com/60196040/138561495-04b02d9c-69b2-4e05-b1ec-604f2eaeb03c.png)



