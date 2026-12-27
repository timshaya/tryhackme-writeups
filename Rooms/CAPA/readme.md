
# CAPA 

Windows-based static analysis tool for malware & otherwise sus executables. 

A quick-ish-scan way to check a .exe / .bin for capabilities based on previously known reverse engineering techniques. E.g. Can it phone home?  


## Task 2: How CAPA works

```bash
PS C:\Users\Administrator\Desktop\capa> capa.exe .\cryptbot.bin 
matching:  51%|█████████████████▊                 | 4854/9522 [00:49<00:31, 147.11 functions/s, skipped 0 library functions]
```

<table>
<thead>
    <tr>
    <td>Option</td>
    <td>Description</td>
    <td>Sample Syntax</td>
    </tr>
</thead>
<tbody>
    <tr>
        <td>-h or --help</td>
        <td>Show this help message and exit.</td>
        <td>capa -h</td>
    </tr>
    <tr>
        <td>-v or --verbose</td>
        <td>Enable verbose result document.</td>
        <td>capa.exe .\cryptbot.bin -v</td>
    </tr>
    <tr>
        <td>-vv or --vverbos</td>
        <td>Enable a very verbose result document.</td>
        <td>capa.exe .\cryptbot.bin -vv</td>
    </tr>    
</tbody>
</table>

#### Q: What command-line option would you use if you need to check what other parameters you can use with the tool? Use the shortest format.
A: -h

#### Q: What command-line options are used to find detailed information on the malware's capabilities? Use the shortest format.
A: -v 

#### Q: What command-line options do you use to find very verbose information about the malware's capabilities? Use the shortest format.
A: -vv

#### Q: What PowerShell command will you use to read the content of a file?
A: Get-Content 

<br />
<img src="/images/" width="800"> 
<br /><br />




## Task 3: Disecting CAPA Results, Part 1: General info, MITRE & MAEC 

#### Q: What is the sha256 of cryptbot.bin?
A: ae7*************************************************************

#### Q: What is the Technique Identifier of Obfuscated Files or Information?
A: T1027

#### Q: What is the Sub-Technique Identifier of Obfuscated Files or Information::Indicator Removal from Tools?
A: T1027.005

#### Q: Which MAEC value does CAPA assign to a file that writes a file to disk and then runs it?
A: launcher

#### Q: Which MAEC value does CAPA assign to a file showing behaviors such as fetching additional payloads or resources from the internet?
A: 

#### Q:
A: 
<br /><br />




## Task 4: Disecting CAPA Results, Part 2: Malware Behvior Catalogue 

#### Q: What serves as a catalogue of malware objectives and behaviors?
A: Malware Behvior Catalogue (MBC) 

#### Q: Which field is based on ATT&CK tactics in the context of malware behavior?
A: Objective

#### Q: What is the Identifier of "Create Process" micro-behavior?
A: C0017

#### Q: What is the behavior with an Identifier of B0009?
A: Virtual Machine Detection

#### Q: Malware can be used to obfuscate data using base64 and XOR. What is the related micro-behavior for this?
A: Encode Data

#### Q: Which micro-behavior refers to "Malware is capable of initiating HTTP communications"?
A: HTTP Communication

