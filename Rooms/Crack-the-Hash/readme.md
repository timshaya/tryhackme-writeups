# CRACK THE HASH 


## LEVEL 1 

#### Answer the questions below

1. 48bb6e862e54f2a795ffc4e541caed4d

```bash 
echo '48bb6e862e54f2a795ffc4e541caed4d' > hash1.txt 
john --format=raw-MD5 --wordlist=/usr/share/wordlists/rockyou.txt hash1.txt 
e*** 
```

2. CBFDAC6008F9CAB4083784CBD1874F76618D2A97 

https://hashes.com/en/tools/hash_identifier
SHA1 
```bash 
echo 'CBFDAC6008F9CAB4083784CBD1874F76618D2A97' > hash2.txt 
john --format=raw-SHA1 --wordlist=/usr/share/wordlists/rockyou.txt hash2.txt 
p**********
```

3. 1C8BFE8F801D79745C4631D09FFF36C82AA37FC4CCE4FC946683D7B336B63032
    
https://hashes.com/en/tools/hash_identifier
SHA256
```bash 
echo '1C8BFE8F801D79745C4631D09FFF36C82AA37FC4CCE4FC946683D7B336B63032' > hash3.txt 
john --format=raw-SHA256 --wordlist=/usr/share/wordlists/rockyou.txt hash3.txt 
l******
```

4. $2y$12$Dwt1BZj6pcyc3Dy1FWZ5ieeUznr71EeNkJkUlypTsgbX1H68wsRom

https://hashcat.net/wiki/doku.php?id=example_hashes 
bcrypt $2*$, Blowfish (Unix) 

https://hashes.com/en/tools/hash_identifier
bcrypt $2*$, Blowfish (Unix)
```bash 
echo '$2y$12$Dwt1BZj6pcyc3Dy1FWZ5ieeUznr71EeNkJkUlypTsgbX1H68wsRom' > hash4.txt
john --format=bcrypt --wordlist=/usr/share/wordlists/rockyou.txt hash4.txt 
    #took too long 

hashcat -m 3200 -a 3 hash4.txt '?l?l?l?l' --status

    '-a 3' selects mask-attack mode: it tests candidate strings generated from the mask ?l?l?l?l 
        each ?l represents one lowercase letter.

    took a LOOOOONG time 
```

4.b Created a shortened rockyou with just the original's four letter words, since the answer hint suggested 4 characters: 

```bash 
grep -E '^[[:alpha:]]{4}$' /usr/share/wordlists/rockyou.txt > rockyou-4letters.txt 

hashcat -m 3200 -a 0 hash4.txt rockyou-4letters.txt 

###check if hashcat's recovered anything: 
hashcat --show -m 3200 hash4.txt

b***:$2y$12$Dwt1BZj6pcyc3Dy1FWZ5ieeUznr71EeNkJkUlypTsgbX1H68wsRom
```



5. 279412f945939ba78ce0758d3fd83daa

https://hashes.com/en/tools/hash_identifier
MD4 
```bash 
echo '279412f945939ba78ce0758d3fd83daa' > hash5.txt
john --format=Raw-MD4 --wordlist=/usr/share/wordlists/rockyou.txt hash5.txt 
## - no luck 

hashcat -m 900 -a 0 hash5.txt /usr/share/wordlists/rockyou.txt 

    hashcat -m 900 -a 0 hash5.txt /usr/share/wordlists/rockyou.txt --status 
    hashcat --show -m 900 hash5.txt
## - no luck 
```

The Rainbow Table at crackstation.net worked:  
```bash  
E*********: 279412f945939ba78ce0758d3fd83daa
```



## LEVEL 2


#### 1. SHA-256 

Hash: 
F09EDCB1FCEFC6DFB23DC3505A882655FF77375ED8AA2D1C13F640FCCC2D0C85


https://hashes.com/en/decrypt/hash
f09edcb1fcefc6dfb23dc3505a882655ff77375ed8aa2d1c13f640fccc2d0c85:SHA256PLAIN

https://hashcat.net/wiki/doku.php?id=example_hashes
https://github.com/hashcat/hashcat/blob/master/docs/hashcat-example-hashes.md
1400  SHA-256 
```bash 
echo 'F09EDCB1FCEFC6DFB23DC3505A882655FF77375ED8AA2D1C13F640FCCC2D0C85' > hash2_1.txt

hashcat -m 1400 -a 0 hash2_1.txt /usr/share/wordlists/rockyou.txt 
hashcat -m 1400 -a 0 hash2_1.txt /usr/share/wordlists/rockyou.txt --status
hashcat --show -m 1400 hash5.txt

p****:f09edcb1fcefc6dfb23dc3505a882655ff77375ed8aa2d1c13f640fccc2d0c85
```

#### 2. NTLM 

Hash: 
1DFECA0C002AE40B8619ECF94819CC1B

https://hashes.com/en/decrypt/hash
NTLM 

https://hashcat.net/wiki/doku.php?id=example_hashes 
https://github.com/hashcat/hashcat/blob/master/docs/hashcat-example-hashes.md
1000 - NTLM 
```bash 
echo '1DFECA0C002AE40B8619ECF94819CC1B' > hash2_2.txt

hashcat -m 1000 -a 0 hash2_2.txt /usr/share/wordlists/rockyou.txt 
hashcat -m 1000 -a 0 hash2_2.txt /usr/share/wordlists/rockyou.txt --status
hashcat --show -m 1000 hash2_2.txt

n6**********:1dfeca0c002ae40b8619ecf94819cc1b
```


#### 3. sha512crypt

Hash: 
$6$aReallyHardSalt$6WKUTqzq.UQQmrm0p/T7MPpMbGNnzXPMAXi4bJMl9be.cfi3/qxIf.hsGpS41BqMhSrHVXgMpdjS6xeKZAs02.

Salt: 
aReallyHardSalt

    Sans Salt: 
    $6$$6WKUTqzq.UQQmrm0p/T7MPpMbGNnzXPMAXi4bJMl9be.cfi3/qxIf.hsGpS41BqMhSrHVXgMpdjS6xeKZAs02.

https://github.com/hashcat/hashcat/blob/master/docs/hashcat-example-hashes.md
$6$*:  1800 - sha512crypt

```bash 
echo '$6$aReallyHardSalt$6WKUTqzq.UQQmrm0p/T7MPpMbGNnzXPMAXi4bJMl9be.cfi3/qxIf.hsGpS41BqMhSrHVXgMpdjS6xeKZAs02' > hash2_3.txt

hashcat -m 1800 -a 0 hash2_3.txt /usr/share/wordlists/rockyou.txt --status
hashcat --show -m 1800 hash2_3.txt
```

- hashcat took a long time and struggled to crack on the THM VM, no results; john also had no luck 

https://hashes.com/en/decrypt/hash
```bash 
$6$aReallyHardSalt$6WKUTqzq.UQQmrm0p/T7MPpMbGNnzXPMAXi4bJMl9be.cfi3/qxIf.hsGpS41BqMhSrHVXgMpdjS6xeKZAs02.:waka99:sha512crypt $6$, SHA512 (Unix)
waka99
[screenshot]
```


#### 4. HMAC-SHA1 (key = $salt)

Hash: 
e5d8870e5bdd26602cab8dbe07a942c8669e56d6

Salt: 
tryhackme


https://github.com/hashcat/hashcat/blob/master/docs/hashcat-example-hashes.md
160 - HMAC-SHA1 (key = $salt)  

I found the HMAC-SHA1 in the hashcat example hashes list - there is an HMAC-SHA1 pass and HMAC-SHA1 salt mode there. 
I'm assuming for this questions the mode is 160 HMAC-SHA1 (key = $salt), since the room specifically proivides a salt in this case. Therefore, my echo command to save this has in a .txt for use by hashcat or john is will use this 
hash:salt combination: 

```bash 
echo 'e5d8870e5bdd26602cab8dbe07a942c8669e56d6:tryhackme' > hash2_4.txt 
 
hashcat -m 160 -a 0 hash2_4.txt /usr/share/wordlists/rockyou.txt --status

    e5d8870e5bdd26602cab8dbe07a942c8669e56d6:tryhackme:48**********
    Session..........: hashcat                                
    Status...........: Cracked
    Hash.Mode........: 160 (HMAC-SHA1 (key = $salt))
    Hash.Target......: e5d8870e5bdd26602cab8dbe07a942c8669e56d6:tryhackme
    Time.Started.....: Tue Nov 17 17:01:29 2026 (18 secs)
    Time.Estimated...: Tue Nov 17 17:01:47 2026 (0 secs)
    Kernel.Feature...: Pure Kernel
    Guess.Base.......: File (/usr/share/wordlists/rockyou.txt)
    Guess.Queue......: 1/1 (100.00%)
    Speed.#1.........:   716.0 kH/s (0.48ms) @ Accel:256 Loops:1 Thr:1 Vec:8
    Recovered........: 1/1 (100.00%) Digests (total), 1/1 (100.00%) Digests (new)
    Progress.........: 12313088/14344384 (85.84%)
    Rejected.........: 0/12313088 (0.00%)
    Restore.Point....: 12312576/14344384 (85.84%)
    Restore.Sub.#1...: Salt:0 Amplifier:0-1 Iteration:0-1
    Candidate.Engine.: Device Generator
    Candidates.#1....: 48162440 -> 4814511
    Hardware.Mon.#1..: Util: 60%
    Started: Tue Nov 17 17:00:54 2026
    Stopped: Tue Nov 17 17:01:48 2026

hashcat --show -m 160 hash2_4.txt
```














