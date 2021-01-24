# Technology used:
1. PEFile

PEFile is a multi-platform Python module to parse and work with Portable Executable (PE) files. For our case, this was used for the extraction of all the fields, headers and sections of every PE file which will be processed/analyzed within our toolkit. Based on each PE file’s data, we will then conduct static analysis on each PEFile based on 3 aspects, its entropy details, anomalies within the file, and its functionalities. This result of this analysis will determine if the file is malicious.

# Implementation
1. PEDetails Class

The PEDetails leverages the PEFile library to extract relevant attributes of interests within a given PE file. The data can then be used within other modules for correlation/classification/analysis.

2. Entropy Analyzer

Entropy is the measurement of “randomness” of data and this technique is widely used within malware analysis for various reasons. Files with high entropy are often packed, encrypted or obfuscated, indicating that the file author has the intent to obscure information/codes in a file. The Entropy Analyzer class is responsible for calculating the entropy of the whole PE file as well as all the import sections. Based on the calculated value, it will indicate the likelihood of it being packed/encrypted tied with its confidence level. The predefined values are crafted defined with reference to a statistics result from a research paper.

3. Imports Analyzer

The import table lists which functions the PE file imports and from there we can identify what its nature/functionalities are.

Rulesets can be found in the documentation

4. Heuristic Analyzer

The responsibility of the HeuristicsAnalyser is to check for anomalies within the PE file structure and broken conventions which are often found within malware. List of features we extract which are widely found within malign PE files can be found in the documentation. 


# Comparison with existing solutions

An existing solution, PEStudio, has everything including signature detection which is, unfortunately, very time consuming. The loading time for one file takes a few minutes and is not viable for triage analysis as analysis of host machines could potentially contain hundreds, if not thousands of such PEs. The time required to analyze all these PEs is very unrealistic.

PEStudio also does not  provide scripting capabilities to analyze PEs in large batches. 
In this module of the tool, we specifically target those attributes which do not require a lot of time to extract and only highlight those anomalies which are very often seen in malwares. 

Another existing solution, CFF Explorer, does not have correlation capabilities unlike ours.
In our PE module, rulesets (imports) are scalable in the sense that the user(s) can add their own patterns in and fine tune the severity based on their needs. 


## Report issues
PE heuristic analysis related issues, contact [@vangeance666](https://github.com/vangeance666)






