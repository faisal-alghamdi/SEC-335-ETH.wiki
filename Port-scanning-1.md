![image](https://user-images.githubusercontent.com/60196040/133295356-9cd35270-d213-4a66-86a9-5e45a16fe251.png)


[RESORCE PAGE CODE](https://github.com/faisal-alghamdi/SEC335/blob/main/Port%20Scanning%201)



![image](https://user-images.githubusercontent.com/60196040/132726590-6fb4ade6-5c2b-4f42-af88-6e8fd77c13f0.png)




![image](https://user-images.githubusercontent.com/60196040/132727392-7353d589-d8cf-40a5-b34e-ee30c932cd31.png)




![image](https://user-images.githubusercontent.com/60196040/132727933-ea3bcc75-0ba6-41a3-a1b1-e28caf208443.png)








![image](https://user-images.githubusercontent.com/60196040/132728186-af5721c6-e115-45e3-b33b-7c2872bc2d83.png)















![image](https://user-images.githubusercontent.com/60196040/132726590-6fb4ade6-5c2b-4f42-af88-6e8fd77c13f0.png)

ping the target and see the traffic on Wireshark 

![image](https://user-images.githubusercontent.com/60196040/132378043-0d6f6f73-7951-4dd8-a3db-646de3cd55b8.png)

![image](https://user-images.githubusercontent.com/60196040/132727392-7353d589-d8cf-40a5-b34e-ee30c932cd31.png)

This script will ping ip's in the range of 10.0.5.2 - 10.0.5.50 and output of the list "up ip address" 

`for ip in $(seq 2 50); do (ping 10.0.5.$ip -c 1 -W .5 > /dev/null && echo "10.0.5.$ip" &) ; done > sweep2.txt`

![image](https://user-images.githubusercontent.com/60196040/132376826-0cd5ed21-9d35-435e-9672-992632022d5d.png)

![image](https://user-images.githubusercontent.com/60196040/132727933-ea3bcc75-0ba6-41a3-a1b1-e28caf208443.png)


What is fping?
fping is a program to send ICMP echo probes to network hosts, similar to ping, but much better performing when pinging multiple hosts. fping has a very long history: Roland Schemers did publish a first version of it in 1992 and it has established itself since then as a standard tool for network diagnostics and statistics.

fping --help will print all flags !

i used this flags -A -g -q to find the range if the ip 
![image](https://user-images.githubusercontent.com/60196040/132369840-437296e3-3889-4c23-b32c-2802e67ffbbd.png)


![image](https://user-images.githubusercontent.com/60196040/132728186-af5721c6-e115-45e3-b33b-7c2872bc2d83.png)

`nmap -sn 10.0.5.20` 
![image](https://user-images.githubusercontent.com/60196040/132371211-e260e538-2b86-4bb8-be6b-bf888f89eb00.png)



![image](https://user-images.githubusercontent.com/60196040/132728622-ea9f33da-1c8e-4f37-b9dd-872a7ee3c144.png)


Destination ports and protocols were used in test?

PORT 80 – 443 – 46852 

Nmap use TCP protocol 
Fping use ICMP protocol


![image](https://user-images.githubusercontent.com/60196040/132728823-82df2e64-662c-474c-8f73-a5aaebfe700a.png)



`nmap -sn 10.0.5.22` 

`ping 10.0.5.22`


![image](https://user-images.githubusercontent.com/60196040/132373134-b158e776-4705-40d8-a796-2e74c6dbf858.png)

![image](https://user-images.githubusercontent.com/60196040/132729074-7df9bc3f-3377-46fe-a6bf-80bdf69a649c.png)

run the command with sudo 
`sudo nmap -sn 10.0.5.22`
![image](https://user-images.githubusercontent.com/60196040/132373994-09ee7889-9729-4a55-b094-ce09d19e9c88.png)

![image](https://user-images.githubusercontent.com/60196040/132729430-5271dbfd-43b4-4be3-8b8d-2afa4fbc9d8e.png)


This command will conducts an nmap -sn scan of 10.0.5.2-50
 
`sudo nmap -T3 -sP -n 10.0.5.2-22 -oG - | awk '/Up$/{print $2}' |tee sweep.txt` 

![image](https://user-images.githubusercontent.com/60196040/132378508-e6307a06-3668-4588-b618-dc96deccf2b9.png)

















