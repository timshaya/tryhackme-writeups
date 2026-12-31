# TryHackMe Write Ups 

Walk-throughs and write-ups for TryHackMe rooms I've completed. Each write up includes the steps I took to complete the practical tasks & what I learned along the way. Each room will have its own folder under Rooms/.

<table>
<thead>
    <tr>
    <td>Room</td>
    <td>Difficulty</td>
    <td>OS</td>
    <td>Description</td>
    <td>Topics</td>
    </tr>
</thead>
<tbody>
    <tr>
        <td><a href="Rooms/JWT-Security/readme.md">JWT Security</a></td>
        <td>Easy</td>
        <td>Linux</td>
        <td>Focus on the 7 JWT vulenerability scenarios mentioned in the THM room. Linked relevant CVEs at the top of each scenario.</td>
        <td>CTF, Signature Validation, Signature Algorithm Downgrade, Weak Symmetric Secrets, Signature Algorithm Confusion, exp, Cross-Service Relay</td>
    </tr>
    <tr>
        <td><a href="Rooms/Wifi-Attacking-Weak-EAP/readme.md">WiFi: Attacking Weak & Misconfigured EAP</a></td>
        <td>Hard</td>
        <td>Linux</td>
        <td>Read an enterprise login off the air, then defeat EAP-TLS by stealing its CA key.</td>
        <td>EAP-MD5, PEAP and EAP-TTLS, EAP-TLS, Monitor Mode, airmon-ng, airodump-ng, aireplay-ng, tshark, hashcat, MD5, EAP authentication downgrade attack, CA, enumeration with EAP_buster, rogue AP simulation w/ hostapd-mana </td>
    </tr>     
    <tr>
        <td><a href="Rooms/Biblioteca/readme.md">Biblioteca</a></td>
        <td>Medium</td>
        <td>Linux</td>
        <td>given the server's IP address, find the user flag & root flag</td>
        <td>CTF; Enumeration with Nmap; initial access thru SQL injection with sqlmap; lateral movement using Hydra to crack weak password of another user; privelege escalation via sudo access of other user; Library Hijacking</td>
    </tr>   
    <tr>
        <td><a href="Rooms/Ultra-Tech/readme.md">UltraTech</a></td>
        <td>Medium</td>
        <td>Linux</td>
        <td>grey-box assessment, given the company's name (UltraTech) and server's IP address</td>
        <td>CTF; Enumeration with Nmap, dirb, gobuster; vulnerable node.js API; Command Injection</td>
    </tr>    
    <tr>
        <td><a href="Rooms/hLLM-Alone/readme.md">hLLM Alone</a></td>
        <td>Easy</td>
        <td>LLM</td>
        <td>phishing analysis with LLMs, next-token, hallucination, typosquatting</td>
        <td>THM's Advent of Cyber, 2026</td>
    </tr>     
    <tr>
        <td><a href="Rooms/Blue/readme.md">Blue</a></td>
        <td>Easy</td>
        <td>Windows</td>
        <td>Deploy & hack into a Windows machine, leveraging common misconfigurations (SMB1).</td>
        <td>CTF; Recon with Nmap; MS17-010; Gaining access & privelege escalation with Metasploit;</td>
    </tr>    
    <tr>
        <td><a href="Rooms/Tomghost/readme.md">tomghost</a></td>
        <td>Easy</td>
        <td>Linux</td>
        <td>Tomcat - ID'd recent vulnerabilities to try exploit the system, read files that you should not have access to.</td>
        <td>CTF, ghostcat vulnerability, Nmap, Gobuster, GTFObins, privelege escalation</td>
    </tr>          
    <tr>
        <td><a href="Rooms/Crack-the-Hash/readme.md">Crack the Hash</a></td>
        <td>Easy</td>
        <td>Linux</td>
        <td>Cracking hashes challenges using Hashcat, John the Ripper</td>
        <td>CTF, John The Ripper, Hashcat</td>
    </tr>    
    <tr>
        <td><a href="Rooms/Easy-Peasy/readme.md">Easy Peasy CTF</a></td>
        <td>Easy</td>
        <td>Linux</td>
        <td>Locating a hidden directory to get initial access to a vulnerable machine. Then escalating privileges through a vulnerable cronjob.</td>
        <td>CTF, CyberChef, Hashcat, curl, dirb, gobuster, Nmap, Apache, SSH, steghide</td>
    </tr>  
<!--
    <tr>
        <td>Basic Pen Testing</td>
        <td>Easy</td>
        <td>Linux</td>
        <td></td>
        <td>CTF, Nmap, Gobuster, SSH, John The Ripper</td>
    </tr>  
-->
     <tr>
        <td><a href="Rooms/Shells-Overview/readme.md">Shells Overview</a></td>
        <td>Easy</td>
        <td>Linux</td>
        <td></td>
        <td>Learning module</td>
    </tr>      
    <tr>
        <td><a href="Rooms/Metasploit-Exploitation/readme.md">Metasploit: Exploitation</a></td>
        <td>Easy</td>
        <td>Linux</td>
        <td></td>
        <td>Learning module</td>
    </tr>    
     <tr>
        <td><a href="Rooms/Metasploit-Meterpreter/readme.md">Metasploit: Meterpreter</a></td>
        <td>Easy</td>
        <td>Linux</td>
        <td></td>
        <td>Learning module</td>
    </tr>  
     <tr>
        <td><a href="Rooms/Hydra/readme.md">Hydra</a></td>
        <td>Easy</td>
        <td>Linux</td>
        <td></td>
        <td>Learning module</td>
    </tr>          
    <tr>
        <td><a href="Rooms/Burp-Suite-Basics/readme.md">Burp Suite Basics</a></td>
        <td>Easy</td>
        <td>Linux</td>
        <td></td>
        <td>Burp Suite Community Edition</td>
    </tr>      
    <tr>
        <td><a href="Rooms/SQLmap/readme.md">SQLmap</a></td>
        <td>Easy</td>
        <td>Linux</td>
        <td></td>
        <td>Learning module</td>
    </tr>  
     <tr>
        <td><a href="Rooms/Gobuster/readme.md">Gobuster</a></td>
        <td>Easy</td>
        <td>Linux</td>
        <td></td>
        <td>Learning module</td>
    </tr>    
    <tr>
        <td><a href="Rooms/CAPA/readme.md">CAPA</a></td>
        <td>Easy</td>
        <td>Windows</td>
        <td></td>
        <td>Learning module</td>
    </tr>           
    <tr>
        <td><a href="Rooms/Snort/readme.md">Snort</a></td>
        <td>Easy</td>
        <td>Linux</td>
        <td></td>
        <td>Learning module. <br />
        <a href="Rooms/Snort/snort-rules.md">Snort rules write up</a></td>
    </tr>   

</tbody>
</table>