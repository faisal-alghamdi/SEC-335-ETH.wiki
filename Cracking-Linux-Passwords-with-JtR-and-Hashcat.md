![image](https://user-images.githubusercontent.com/60196040/132726590-6fb4ade6-5c2b-4f42-af88-6e8fd77c13f0.png)

> Here i run `sudo cat /etc/passwd | tail -n 3` to see the last 3 /etc/passwd

> Also i run `sudo cat /etc/shadow | tail -n 3` to see the last 3 hashes in that file

![image](https://user-images.githubusercontent.com/60196040/137834244-6171c0c3-d06b-4d68-9404-45473ac2814a.png)



![image](https://user-images.githubusercontent.com/60196040/132727392-7353d589-d8cf-40a5-b34e-ee30c932cd31.png)

> This are the `slat` and the `passwords`

![image](https://user-images.githubusercontent.com/60196040/137834561-69b818ae-09e3-4c1c-9b9e-9944872b3f31.png)



![image](https://user-images.githubusercontent.com/60196040/132727933-ea3bcc75-0ba6-41a3-a1b1-e28caf208443.png)


> Here i run this command to unshadow the `shadow file`.

![image](https://user-images.githubusercontent.com/60196040/137835014-0e27ba85-08ef-4dc0-b601-4a388767f23c.png)






![image](https://user-images.githubusercontent.com/60196040/132728186-af5721c6-e115-45e3-b33b-7c2872bc2d83.png)


> Here i run john with specific wordlist that i created for donna to keep the proses fast.

![image](https://user-images.githubusercontent.com/60196040/137835349-cc112668-47ef-4a01-922b-b9cceb18bb24.png)



![image](https://user-images.githubusercontent.com/60196040/132728622-ea9f33da-1c8e-4f37-b9dd-872a7ee3c144.png)


> Here i use python reverse engineer against shadow file 
python -c 'import crypt; print crypt.crypt("1Donna", "$6$dcWhK1FA")'
$6$dcWhK1FA$4WGnp15wmCJIE4Qn9dl/jbCviuZlUj0N/ILoIXkq4QpoaGaIwxetSEHqXq47yfyfrC6Pr0Zn9Ak.iBZ795fga0


![image](https://user-images.githubusercontent.com/60196040/137835598-5b75ab70-7181-455c-bea6-db07b20f5029.png)
 

![image](https://user-images.githubusercontent.com/60196040/132728823-82df2e64-662c-474c-8f73-a5aaebfe700a.png)

> Here i run 
hashcat -m 1800 -a 0 cracked.txt 3usersshadow.txt /usr/share/wordlists/rockyou.txt



![image](https://user-images.githubusercontent.com/60196040/132729074-7df9bc3f-3377-46fe-a6bf-80bdf69a649c.png)



![image](https://user-images.githubusercontent.com/60196040/132729430-5271dbfd-43b4-4be3-8b8d-2afa4fbc9d8e.png)






















