# SeeTwo 

https://tryhackme.com/room/seetworoom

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







