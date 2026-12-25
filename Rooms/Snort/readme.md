# <a href="https://tryhackme.com/room/idsfundamentals" target="_blank">IDS Fundamentals: Snort</a> 

## Task 4: SNORT usage 

```bash
# /usr/local/etc/snort
ubuntu@tryhackme: /etc/snort
ubuntu@tryhackme:~$ ls /etc/snort
Intro_to_IDS.pcap      community-sid-msg.map  reference.config  snort.conf         snort.lua       unicode.map
classification.config  gen-msg.map            rules             snort.debian.conf  threshold.conf

ubuntu@tryhackme: cd rules 
ubuntu@tryhackme:/etc/snort/rules$ cat web-attacks.rules | less
        
```

#### Rule Format

```bash
alert [protocol] [source IP] [source port] -> [destination IP] [dest port] (msg:"message";  sid:signature;  rule:revision)
                                                                           # rules metadata

alert icmp 10.10.4.2 25 -> 10.10.2.34 25 (msg:"Ping detected";  sid:1; rule:1)                                                              

```


## Task 5: Practical Lab

I was handed a PCAP file named "Intro_to_IDS.pcap", which contained the network traffic captured during an attack. 

Used Snort on this PCAP file and answer the questions given in this task.

#### Q: What is the IP address of the machine that tried to connect to the subject machine using SSH?
A: 10.11.90.211

```bash 
ubuntu@tryhackme:~$ cd /etc/snort/
ubuntu@tryhackme:/etc/snort$ ls
Intro_to_IDS.pcap      community-sid-msg.map  reference.config  snort.conf         snort.lua       unicode.map
classification.config  gen-msg.map            rules             snort.debian.conf  threshold.conf

ubuntu@tryhackme:/etc/snort$ sudo snort -q -l /etc/snort -r Intro_to_IDS.pcap -A alert_fast -c /etc/snort/snort.lua
07/18-12:52:59.337559 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:52:59.510662 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:52:59.510663 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:52:59.693619 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:52:59.696547 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:52:59.696584 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:52:59.867507 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:52:59.868435 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:00.050645 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:00.057313 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:00.272189 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:00.444487 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:00.444488 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:00.623967 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:00.647745 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:00.830895 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:00.830918 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:01.364435 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:01.366033 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:01.536660 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:01.536660 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:01.710516 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:01.710517 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:01.710548 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:01.763394 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:08.992981 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:09.167665 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:09.923610 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.097583 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.292052 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.396573 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.467526 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.571659 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.609756 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.783691 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.783692 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.783776 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.783976 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.783976 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.784025 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:10.960866 [**] [1:1000002:1] "SSH Connection Detected" [**] [Priority: 0] {TCP} 10.11.90.211:54334 -> 10.10.161.151:22
07/18-12:53:16.954348 [**] [1:1000001:1] "Ping Detected" [**] [Priority: 0] {ICMP} 10.11.90.211 -> 10.10.161.151
07/18-12:53:16.954377 [**] [1:1000001:1] "Ping Detected" [**] [Priority: 0] {ICMP} 10.10.161.151 -> 10.11.90.211
07/18-12:53:17.956812 [**] [1:1000001:1] "Ping Detected" [**] [Priority: 0] {ICMP} 10.11.90.211 -> 10.10.161.151
07/18-12:53:17.956842 [**] [1:1000001:1] "Ping Detected" [**] [Priority: 0] {ICMP} 10.10.161.151 -> 10.11.90.211
07/18-12:53:18.972925 [**] [1:1000001:1] "Ping Detected" [**] [Priority: 0] {ICMP} 10.11.90.211 -> 10.10.161.151
07/18-12:53:18.972956 [**] [1:1000001:1] "Ping Detected" [**] [Priority: 0] {ICMP} 10.10.161.151 -> 10.11.90.211
ubuntu@tryhackme:/etc/snort$         
```

#### Q: What other rule message besides the SSH message is detected in the PCAP file? 
A: Ping Detected


#### Q: What is the Signature ID (sid) of the rule that detects SSH?
A: 1000002
<br /> 


#### Snort Rule Practice 

I'd start by setting up Snort 3 in IDS mode to listen just behind my Firewall for anything that made it thru the firewall and was able to scan the internal network. Alerts should be less frequent than when Snort listens outside the firewall but each alert will need to be investigated thoroughly. 

```bash

# alert icmp 10.10.4.2 25 -> 10.10.2.34 25 (msg:"Ping detected"; sid:1 rule:1) 

#TODO: make this dynamic: metadata:created_at 2026-12-24;
alert tcp any any -> $HOME_NET (msg: "Possible SYN scan attempt"; flags:S; detection_filter:track by_src, count 20, seconds 10; classtype:attempted-recon; priority:3; metadata:created_at 2026-12-24; sid:1000001; rule:2; rev:1;)
# 
#sid:1000001 - Snort's custom rules (/local.snort) start at "sid:1000000" 


```