## Custom Snort Rules for Recon / Scanning & Enumeration Attempts 

For Snort 3 in NIDS mode, listening just behind the Firewall for any scans that made it thru the firewall and were able to scan the internal network. Alerts should be less frequent than when Snort listens outside the firewall but each alert will need to be investigated thoroughly. 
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

# Repeated first fragments from one source IP over a 60-second period 
#   https://docs.snort.org/rules/options/non_payload/fragbits
#   https://docs.snort.org/rules/options/non_payload/fragoffset 
# A potentially useful starting point for spotting a burst of fragmentation, but it can also alert on legitimate fragmented traffic. Test it, compare the alerts with your network’s normal traffic and adjust the count and time window accordingly.
alert ip any any -> $HOME_NET any (
    msg:"Possible fragmented scan";
    fragbits:M;
    fragoffset:0;
    detection_filter:track by_src, count 10, seconds 60;
    classtype:attempted-recon;
    priority:3;
    sid:1000006;
    rev:1;
)

```
 
#### Noisier scans, less likely to make it past the firewall:  

```bash  
# Possible - TCP scan; noisy (but, so is ARTEX activity in 2026) 
alert tcp any any -> $HOME_NET any (
    msg:"Possible burst of established TCP connections"; 
    flow:to_server,established; 
    detection_filter:track by_src, count 30, seconds 20; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000007; 
    rev:1;
)

# Broad UDP burst indicator 
alert udp any any -> $HOME_NET any (
    msg:"Possible burst of UDP probes"; 
    detection_filter:track by_src, count 30, seconds 20; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000008; 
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
    sid:1000009; 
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
    sid:1000010; 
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
    sid:1000011; 
    rev:1;
)

# IPv6 mDNS multicast traffic (may be normal local discovery) 
alert udp any any -> ff02::fb 5353 (
    msg:"High-rate IPv6 mDNS traffic"; 
    detection_filter:track by_src, count 40, seconds 20; 
    classtype:attempted-recon; 
    priority:3; 
    sid:1000012; 
    rev:1;
)
```


## Interesting reading based on recent events:  
<a href="https://github.com/unixfreaxjp/malwaremustdie/blob/master/etc/artex-stix-osquery-sigma-kql-snort-suricata-yara/snort3/mmd-artex-snort3.rules">Snort 3 rules for ARTEX alerts</a> for signature-based attacks.  

