

## Introduction to the tool

In the contemporary field of digital forensics, the agglomeration of different independent forensic tools is essential for proper forensic analysis, which usually require an arduous amount of manual labor. The team has come up with a solution to aid incident responders and forensic investigators by swiftly and effectively determining indicators of compromise (IOC) when responding to cyber security incidents, so as to steer and guide follow up investigations in the right direction. 

## The solution
The solution is aimed at providing as much information within the forensic bailiwick of an investigation. Our solution consists of 2 main categories, hardware and software. Under hardware, we will be utilizing the already pre-existing Bash Bunny to dump out the host machine’s RAM data and Event Logs, which will then be analyzed by our software solutions.
The software category consists of a trilogy of modules - a Windows Security Event Log analyzer, a PE static analyzer, and an IOC detector. The solution will also contain a Graphical User Interface (GUI) to not only ease navigation and interaction between modules, but also to display the results in a concise manner for investigators to follow up. This GUI is designed for user-friendliness to ease the job of newer/less experienced investigators, while allowing the user to have a clear overview of their task-at-hand.

The solution aims to reduce manual labor to up to 50%, automating certain processes and correlation that required manual labor. This will inadvertently save time in the crucial first hours of the investigation.
