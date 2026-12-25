
## Snort Rules Practice 

I'd start by setting up Snort 3 in IDS mode to listen just behind my Firewall for anything that made it thru the firewall and was able to scan the internal network. Alerts should be less frequent than when Snort listens outside the firewall but each alert will need to be investigated thoroughly. 
<br />


### Rules for recon attempt alerts   

Had to look up the Control Bits of the TCP header for these to make more sense 
[<a href="https://www.rfc-editor.org/info/rfc9293/#name-tcp-header-format" target="_blank">1</a>], 
[<a href="https://www.ionos.com/digitalguide/server/know-how/introduction-to-tcp/#content-what-is-the-structure-of-the-tcp-header" target="_blank">2</a>], 
[<a href="https://www.baeldung.com/cs/tcp-protocol-syn-ack" target="_blank">3</a>]:   

#### Stealthier scans: 

```bash
# sid:1000001; - Snort's custom rules (/local.snort) start at "sid:1000000" 
# detection_filter:track by_src, count 20, seconds 10; - when the source IP sends 20 tcp SYNs within 10 seconds, alert 
#   https://docs.snort.org/rules/options/post/detection_filter 
# "count 20, seconds 10;" - might need tuning, if generates false positives consistently 
# $HOME_NET - definted via SNORT config 
# should avoid "SYN-ACK" messages because of "any any -> $HOME_NET", since SYN-ACK would be "$HOME_NET -> any any"
alert tcp any any -> $HOME_NET any (
    msg: "Possible SYN scan attempt"; 
    flags:S; 
    detection_filter:track by_src, count 20, seconds 10; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000001; 
    rule:2; 
    rev:1;
)

# flags:0; - no flags set, aka, all of the packet header's 8 Control Bits turned off (all bits = 0).
#    the "Control Bits" octet of the tcp packet header would look like 00000000 in binary 
alert tcp any any -> $HOME_NET any (
    msg:"Possible Null scan attempt";
    flags:0;
    detection_filter:track by_src, count 30, seconds 20;
    classtype:attempted-recon; 
    priority:3; 
    sid:1000002; 
    rev:1;
)

# flags:F - the "Control Bits" octet of the tcp packet header would look like 00000001 in binary  
alert tcp any any -> $HOME_NET any (
    msg:"Possible FIN scan probe"; 
    flags:F; 
    detection_filter:track by_src, count 30, seconds 20; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000003; 
    rev:1;
)

# flags:FPU - the XMAS scan sets the FIN, PSH, and URG flags. the "Control Bits" octet of the tcp packet header would look like 00101001 in binary. The Control Bits order is "CWR, ECE, URG, ACK, PSH, RST, SYN, FIN".   
alert tcp any any -> $HOME_NET any (
    msg:"Possible Xmas scan probe"; 
    flags:FPU; 
    detection_filter:track by_src, count 30, seconds 20; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000004; 
    rev:1;
)

# flags:FA - the Maimon scan sets the FIN, ACK flags. the "Control Bits" octet of the tcp packet header would look like 00010001 in binary (given Control Bits order: "CWR, ECE, URG, ACK, PSH, RST, SYN, FIN").  
alert tcp any any -> $HOME_NET any (
    msg:"Possible Maimon scan probe"; 
    flags:FA; 
    detection_filter:track by_src, count 30, seconds 20; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000005; 
    rev:1; 
)
```
 
#### Noisier scans:  

```bash  
# Possible - TCP scan; noisy (but, so is ARTEX activity in 2026) 
alert tcp any any -> $HOME_NET any (
    msg:"Possible burst of established TCP connections"; 
    flow:to_server,established; 
    detection_filter:track by_src, count 30, seconds 20; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000006; 
    rev:1;
)

# Broad UDP burst indicator 
alert udp any any -> $HOME_NET any (
    msg:"Possible burst of UDP probes"; 
    detection_filter:track by_src, count 30, seconds 20; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000007; 
    rev:1;
)

# IPv4 ICMP echo requests
alert icmp any any -> $HOME_NET any (
    msg:"Likely Burst of ICMPv4 echo requests"; 
    itype:8; 
    icode:0; 
    detection_filter:track by_src, count 20, seconds 15; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000008; 
    rev:1;
)

# IPv6 ICMP echo requests
alert icmp6 any any -> $HOME_NET any (
    msg:"Likely burst of ICMPv6 echo requests"; 
    itype:128; 
    icode:0; 
    detection_filter:track by_src, count 20, seconds 15; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000009; 
    rev:1;
)
```


Note to self:<br /> 
Snort is mainly a signature-based NIDS. For attacks like DNS tunneling, additional confimation might be needed ("160,000 DNS queries in one day to domain "xyz-toolz.com" and no corresponding HTTPS content traffic?").  
[<a href="https://www.paloaltonetworks.com/cyberpedia/what-is-dns-tunneling" target="_blank">1</a>] 
[<a href="https://www.snort.org/rule_docs/1-59974" target="_blank">2</a>] 
[<a href="https://www.snort.org/rule_docs/1-54827" target="_blank">3</a>]

```bash 
# IPv4 mDNS multicast traffic (may be normal local discovery). mDNS queries are sent to a multicast group, not to an individual host like $HOME_NET. The IPv4 mDNS destination is 224.0.0.251 on UDP port 5353. 
alert udp any any -> 224.0.0.251 5353 (
    msg:"Likely high-rate IPv4 mDNS traffic"; 
    detection_filter:track by_src, count 40, seconds 25; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000010; 
    rev:1;
)

# IPv6 mDNS multicast traffic (may be normal local discovery) 
alert udp any any -> ff02::fb 5353 (
    msg:"High-rate IPv6 mDNS traffic"; 
    detection_filter:track by_src, count 40, seconds 20; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000011; 
    rev:1;
)

```


-------------
<br /><br />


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
<br /> <br />


