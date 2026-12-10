# Gobuster 




## Use Case: Directory & File Enumeration 


#### Q: Enumerate the directories of www.offensivetools.thm. Which directory catches your attention?
A: /secret 


```bash 
root@ip-10-64-105-26:~# gobuster dir -u "http://www.offensivetools.thm" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt

===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://www.offensivetools.thm
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt

[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/images               (Status: 301) [Size: 333] [--> http://www.offensivetools.thm/images/]
/home                 (Status: 200) [Size: 8818]
/media                (Status: 301) [Size: 332] [--> http://www.offensivetools.thm/media/]
/templates            (Status: 301) [Size: 336] [--> http://www.offensivetools.thm/templates/]
/modules              (Status: 301) [Size: 334] [--> http://www.offensivetools.thm/modules/]
/plugins              (Status: 301) [Size: 334] [--> http://www.offensivetools.thm/plugins/]
/includes             (Status: 301) [Size: 335] [--> http://www.offensivetools.thm/includes/]
/language             (Status: 301) [Size: 335] [--> http://www.offensivetools.thm/language/]
/components           (Status: 301) [Size: 337] [--> http://www.offensivetools.thm/components/]
/api                  (Status: 301) [Size: 330] [--> http://www.offensivetools.thm/api/]
/cache                (Status: 301) [Size: 332] [--> http://www.offensivetools.thm/cache/]
/libraries            (Status: 403) [Size: 287]
/tmp                  (Status: 301) [Size: 330] [--> http://www.offensivetools.thm/tmp/]
/layouts              (Status: 301) [Size: 334] [--> http://www.offensivetools.thm/layouts/]
/secret               (Status: 301) [Size: 333] [--> http://www.offensivetools.thm/secret/]
/administrator        (Status: 301) [Size: 340] [--> http://www.offensivetools.thm/administrator/]
#...
```


#### Q: Continue enumerating the directory found in question 2. You will find an interesting file there with a .js extension. What is the flag found in this file?
A: THM{R***************}

```bash
root@ip-10-64-105-26:~# gobuster dir -u "http://www.offensivetools.thm" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x .js

===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://www.offensivetools.thm/secret/
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Extensions:              js
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/content              (Status: 301) [Size: 341] [--> http://www.offensivetools.thm/secret/content/]
/uploads              (Status: 301) [Size: 341] [--> http://www.offensivetools.thm/secret/uploads/]
/flag.js              (Status: 200) [Size: 22]

root@ip-10-64-105-26:~# curl http://www.offensivetools.thm/secret/flag.js
THM{R***************}
```
<br />




## Use Case: Subdomain Enumeration 

#### Q: Apart from the dns keyword and the -w flag, which shorthand flag is required for the command to work?
A: -d 

```bash 
#configure DNS resolver first: 
root@ip-10-64-105-26:~# sudo nano /etc/resolv-dnsmasq
root@ip-10-64-105-26:~# /etc/init.d/dnsmasq restart
Restarting dnsmasq (via systemctl): dnsmasq.service.

root@ip-10-64-105-26:~# curl -I --max-time 10 http://www.offensivetools.thm/
HTTP/1.1 200 OK
Date: Thu, 10 Dec 2026 06:24:56 GMT
Server: Apache/2.4.41 (Ubuntu)
Set-Cookie: 4ac9c49b00578cccd1a8caac480308be=fveovjiomkp5vsc9h8o1aqpu22; path=/; HttpOnly
x-frame-options: SAMEORIGIN
referrer-policy: strict-origin-when-cross-origin
cross-origin-opener-policy: same-origin
Expires: Wed, 17 Aug 2005 00:00:00 GMT
Last-Modified: Thu, 10 Dec 2026 06:25:00 GMT
Cache-Control: no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Pragma: no-cache
Content-Type: text/html; charset=utf-8

#run gobuster dns enumeration: 
root@ip-10-64-105-26:~# gobuster dns -d example.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt 
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Domain:     example.thm
[+] Threads:    10
[+] Timeout:    1s
[+] Wordlist:   /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt
===============================================================
Starting gobuster in DNS enumeration mode
===============================================================
Found: www.example.thm

Found: shop.example.thm

Found: WWW.example.thm

Found: academy.example.thm

Found: primary.example.thm

Progress: 4997 / 4998 (99.98%)
===============================================================
Finished
===============================================================
root@ip-10-64-105-26:~# 
```

#### Q: Use the commands learned in this task, how many subdomains are configured for the offensivetools.thm domain?
A: 5

```bash 
root@ip-10-64-105-26:~# gobuster dns -d offensivetools.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt 

===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Domain:     offensivetools.thm
[+] Threads:    10
[+] Timeout:    1s
[+] Wordlist:   /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt
===============================================================
Starting gobuster in DNS enumeration mode
===============================================================
Found: www.offensivetools.thm

Found: forum.offensivetools.thm

Found: store.offensivetools.thm

Found: WWW.offensivetools.thm

Found: primary.offensivetools.thm

Progress: 4997 / 4998 (99.98%)
===============================================================
Finished
===============================================================
```


## Use Case: Vhost Enumeration 

#### Q: Use the commands learned in this task to answer the following question: How many vhosts on the offensivetools.thm domain reply with a status code 200?
A: 4 (main wwww.offensivetools.thm not counted) 

```bash 
root@ip-10-65-100-67:~# gobuster vhost -u "http://10.65.160.221" --domain "offensivetools.thm" -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain --exclude-length 250-320
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:              http://10.65.160.221
[+] Method:           GET
[+] Threads:          10
[+] Wordlist:         /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt
[+] User Agent:       gobuster/3.6
[+] Timeout:          10s
[+] Append Domain:    true
[+] Exclude Length:   263,273,286,277,301,253,257,272,282,284,291,307,313,258,269,305,310,311,312,254,264,274,283,292,308,314,276,285,295,318,319,300,250,251,260,289,293,294,298,303,288,304,309,262,265,266,280,281,296,316,259,261,267,268,255,290,302,306,256,275,279,297,270,271,287,252,278,299,315,317,320
===============================================================
Starting gobuster in VHOST enumeration mode
===============================================================
Found: forum.offensivetools.thm Status: 200 [Size: 2635]
Found: store.offensivetools.thm Status: 200 [Size: 3014]
Found: www.offensivetools.thm Status: 200 [Size: 8806]
Found: WWW.offensivetools.thm Status: 200 [Size: 8806]
Found: secret.offensivetools.thm Status: 200 [Size: 1550]
Progress: 4997 / 4998 (99.98%)
===============================================================
Finished
===============================================================
```



