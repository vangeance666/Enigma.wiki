# Technologies used:
1. Volatility 2.6
2. Python 3
3. [Virustotal API](https://github.com/vangeance666/Enigma/wiki/Virustotal-API)

For random access memory analysis, we will use volatility to deep dive into the acquired ram gathered through the incident response data triage obtained from Bash Bunny. The volatility plugins will be automated by the python script we have created to analyze the ram dump. Extracted exe and dll files from the ram dump will be hashed and will be checked using Virus Total database. Virus total is used in our program to analyze file hashes in order to detect malware such as viruses, worms, trojans and other malicious content using antivirus engines and website scanners. The result is then displayed in the GUI.

# Implementation: 

## Pre-requisites
* Python 3 
* Python Libraries: Hashlib, ipaddress, request, bs4 , subprocesses, csv
* Volatility 2.6 (Exe version)
* RAM Dump

A python script was created to automate the analysis of ram dumps. The script contains the following volatility plugins, which will be used in every analysis. The user does not have to enter the plugins manually using the command line interface.

| Plugin  | Output |
| ------------- | ------------- |
|imageinfo  | Determine the RAM dump’s operating system which will be used as profile for other plugins |
| Pstree  | Shows parent-process relationships  |
| Netscan  | Network connections (address and protocol) that processes are using |
| procdump  | Dumps all processes executables  |
| dlldump | Dumps all dlls linked to processes |
| cmdscan  |Scan for COMMAND_HISTORY buffers  |


When the ram dump is being placed into the program to analyse, it will use “imageinfo” to gather the ram dump’s operating system information, which will provide the suggested profiles to be used for further analysis with other plugins. Upon obtaining the suggested profile, the program will proceed to use all the other plugins listed in the table above. The program will check the output of netscan and conduct a lookup on public ip addresses. The results of the ip address lookup will be populated in the GUI. The program will sanitize the output from Dlldump and procdump by removing the file extension, so the user will not accidentally run programs from the dumped executable files. Subsequently, the program will hash all dumped executables and dll files with MD5 and SHA1 and the hashes will be stored in csv. The rationale of using these two hash algorithms is because the hash will be checked on VirusTotal and VirusTotal database can be searched using these two hash algorithms. Results from each plugin analysis will be saved in a text file in the case folder created from the GUI.
