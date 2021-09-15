![image](https://user-images.githubusercontent.com/60196040/132726590-6fb4ade6-5c2b-4f42-af88-6e8fd77c13f0.png)

Create scrip that scan against 10.0.5.0/24 targeting the TCP port associated with DNS.
  
![image](https://user-images.githubusercontent.com/60196040/133478749-b2d5b980-1e2e-4bae-a651-8c51503beac5.png)




![image](https://user-images.githubusercontent.com/60196040/132727392-7353d589-d8cf-40a5-b34e-ee30c932cd31.png)

[[ portscaner code ]](https://github.com/faisal-alghamdi/SEC-335-ETH/blob/main/Port%20scanner%202)

![image](https://user-images.githubusercontent.com/60196040/132727933-ea3bcc75-0ba6-41a3-a1b1-e28caf208443.png)


./dns-resolver.sh 10.0.5 10.0.5.22

![image](https://user-images.githubusercontent.com/60196040/133483073-e6b5fb36-769d-4f91-8e3a-16f3ef1c81c2.png)






![image](https://user-images.githubusercontent.com/60196040/132728186-af5721c6-e115-45e3-b33b-7c2872bc2d83.png)

[[ Dns-resolver source code ]](https://github.com/faisal-alghamdi/SEC-335-ETH/blob/main/Dns-resolver)



![image](https://user-images.githubusercontent.com/60196040/132728622-ea9f33da-1c8e-4f37-b9dd-872a7ee3c144.png)


-oG - sends "grepable" output to stdout, which gets piped to awk.

/Up$/ selects only lines which end with "Up", representing hosts that are online.

{print $2} prints the second whitespace-separated field, which is the IP address.


![image](https://user-images.githubusercontent.com/60196040/133503002-72712db4-1dfc-4935-b096-c7ef60e8fe73.png)
 


![image](https://user-images.githubusercontent.com/60196040/132728823-82df2e64-662c-474c-8f73-a5aaebfe700a.png)

This the command to cut and grep 

sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep local | cut -d ' ' -f 5,6

-d, --delimiter=DELIM
              use DELIM instead of TAB for field delimiter


-f, --fields=LIST
              select only these fields;  also print any line that contains no delimiter character, unless the -s option
              is specified



![image](https://user-images.githubusercontent.com/60196040/132729074-7df9bc3f-3377-46fe-a6bf-80bdf69a649c.png)



![image](https://user-images.githubusercontent.com/60196040/132729430-5271dbfd-43b4-4be3-8b8d-2afa4fbc9d8e.png)






















