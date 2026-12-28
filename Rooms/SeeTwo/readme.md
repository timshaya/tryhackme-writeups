# <a href="https://tryhackme.com/room/seetworoom" target="_blank">SeeTwo </a>


### Task 1: Investigation 


#### Q: What is the first file that is read? Enter the full path of the file.
A: 

Used curl to grap the evidence.zip file and place it onto the AttackBox machine. Searched for it first using "find" command but didn't find it. To get the below S3 url for curl, I right clicked on the 
"Download Task Files" button in the CTF's intro and selected "Inspect". Switched to the Network tab in my browser's  Developer Tools, clicked the "Download Task Files" button to capture the GET url value. Then used the GET request path here: 
```bash 
root@ip-10-65-106-118:~# curl -L -o evidence2.zip "https://tryhackme-vm-upload.s3.eu-west-1.amazonaws.com/evidence-1698376680956.zip?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIA2YR2KKQM72S2IX6B%2F20261216%2Feu-west-1%2Fs3%2Faws4_request&X-Amz-Date=20261216T180050Z&X-Amz-Expires=120&X-Amz-Signature=bfaeb4de10efb1912157cd518a87e5e17bb071fcb01f2778ffaf7f1b1a0c41c0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject"
```

Then used Terminal to run the cli zip utility to open evidence.zip on AttackBox (since there was no 7zip or over zip app on that box) and opened the decompressed .pcap in Wireshark:  
```bash 
unzip evidence.zip 
ls -la 
wireshark capture.pcap 
```

Opening the pcap, showed a lot of encrypted SSH traffic, which felt like noise in this case because I didn't have the means to decrypt this traffic. Used "tcp.port != 22" filter to refine what's visible. This made it easier to see a 
base-64 GET request in packet 30. 

Right clicked on packet 30 > Follow > TCP Stream <br />
<img src="images/" width="800" /><br />

We can see this is calling out to a basic Python server: 
```
Server: SimpleHTTP/0.6 Python/3.11.4
```

The TCP stream conversation shows a few PNG files encoded in base64. Grabbing the base64 strings from the conversation and using decode Base64 recipe in CyberChef.<br />
<img src="images/" width="800" /><br />
<img src="images/" width="800" /><br />
<img src="images/" width="800" /><br />

Following a walkthru write up <a href="https://readysetexploit.gitlab.io/home/forensics/seetwo/" target="_blank">here</a> - File > Export Objects > HTTP and saved the file as base64_client on AttackBox. 

```bash 
root@ip-10-65-106-118:~/Downloads# cat base64_client | base64 -d > file
root@ip-10-65-106-118:~/Downloads# file file
file: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=7714ff204a0a7dcd042276bab94a99bad4d276f0, for GNU/Linux 2.6.32, stripped
root@ip-10-65-106-118:~/Downloads# ls -la
total 55704
drwxr-xr-x  2 root root     4096 Dec 16 20:43 .
drwx------ 46 root root     4096 Dec 16 18:01 ..
-rw-r--r--  1 root root 16181879 Dec 16 17:51 base64_client
-rw-------  1 root root 16493208 Oct 27  2023 capture.pcap
-rw-r--r--  1 root root 12372032 Dec 16 17:25 evidence-1698376680956.zip
-rw-r--r--  1 root root 11978792 Dec 16 20:43 file
```





