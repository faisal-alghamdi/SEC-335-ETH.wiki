



What is fping?
fping is a program to send ICMP echo probes to network hosts, similar to ping, but much better performing when pinging multiple hosts. fping has a very long history: Roland Schemers did publish a first version of it in 1992 and it has established itself since then as a standard tool for network diagnostics and statistics.

fping --help will print all flags !

i used this flags -A -g -q to find the range if the ip 
![image](https://user-images.githubusercontent.com/60196040/132369840-437296e3-3889-4c23-b32c-2802e67ffbbd.png)


4-
nmap -sn 10.0.5.20 
![image](https://user-images.githubusercontent.com/60196040/132371211-e260e538-2b86-4bb8-be6b-bf888f89eb00.png)



5-

Destination ports and protocols were used in test?

PORT 80 – 443 – 46852 

Nmap use TCP protocol 
Fping use ICMP protocol

6-

nmap -sn 10.0.5.22 

ping 10.0.5.22

![image](https://user-images.githubusercontent.com/60196040/132373134-b158e776-4705-40d8-a796-2e74c6dbf858.png)

7- 
run the command with sudo 
sudo nmap -sn 10.0.5.22
![image](https://user-images.githubusercontent.com/60196040/132373994-09ee7889-9729-4a55-b094-ce09d19e9c88.png)
