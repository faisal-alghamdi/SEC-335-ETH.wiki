
![image](https://user-images.githubusercontent.com/60196040/132726590-6fb4ade6-5c2b-4f42-af88-6e8fd77c13f0.png)

> 1. I open Wireshark on wg0 and filter on tcp port 80
> 2. I execute This command `bash -c "echo > /dev/tcp/10.0.5.20/80"`

![image](https://user-images.githubusercontent.com/60196040/133295356-9cd35270-d213-4a66-86a9-5e45a16fe251.png)


![image](https://user-images.githubusercontent.com/60196040/132727392-7353d589-d8cf-40a5-b34e-ee30c932cd31.png)


![image](https://user-images.githubusercontent.com/60196040/133915256-4ef699ca-a613-43b9-8cf8-abb933f6f24f.png)


![image](https://user-images.githubusercontent.com/60196040/132727933-ea3bcc75-0ba6-41a3-a1b1-e28caf208443.png)



[RESORCE PAGE CODE](https://github.com/faisal-alghamdi/SEC335/blob/main/Port%20Scanning%201)







![image](https://user-images.githubusercontent.com/60196040/132728186-af5721c6-e115-45e3-b33b-7c2872bc2d83.png)

> I start new wireshark session on wg0.  Run a default scan against 10.0.5.22

`sudo nmap 10.0.5.22`

![image](https://user-images.githubusercontent.com/60196040/133915531-dffcc8ff-3d11-436d-93e2-81491382b1a5.png)






![image](https://user-images.githubusercontent.com/60196040/132728622-ea9f33da-1c8e-4f37-b9dd-872a7ee3c144.png)

> Find another open port by used `tcp port ==139` filter 

![image](https://user-images.githubusercontent.com/60196040/133915556-1608625d-65cb-44ab-bd82-fc68c1a8cf0a.png)



![image](https://user-images.githubusercontent.com/60196040/132728823-82df2e64-662c-474c-8f73-a5aaebfe700a.png)

> I Run this nmap command `nmap -Pn  10.0.5.22 -p 3389`

![image](https://user-images.githubusercontent.com/60196040/133915791-fcc73abe-f75a-4ec0-a010-950e0d6445d8.png)





















