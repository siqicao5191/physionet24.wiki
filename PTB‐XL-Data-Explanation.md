## Important Reference (Read this first)
Download with wget for 3.0GB full data: https://physionet.org/content/ptb-xl/1.0.3/records100/#files-panel 

If you are not clear about data fields and their meanings, read: https://www.nature.com/articles/s41597-020-0495-6

## What is WFDB format?
In the WFDB-format every ECG is represented by a tuple of two files, a **dat-file** containing the binary raw data and a corresponding **header file** with same name and hea-extension. 

Reference: https://archive.physionet.org/faq.shtml 

## Data Structure
**records100/, records500/, RECORDS**
* We provide both the original data sampled at 500 Hz as well as a downsampled version at 100 Hz that are stored in respective output folders records100 and records500.
* RECORDS stores all ECG ids and corresponding waveform data file paths, for both records100/ and records500/.

**ptbxl_database.csv**
* scp codes include 5 superclasses and 24 subclasses. See image [here](https://www.nature.com/articles/s41597-020-0495-6/figures/1).
* An scp code is a dict of {diagnose : likelihood} pairs.

**scp_statements.csv**
* This file includes SCP codes and their super or sub categories.

**example_physionet.py**
* You can use this file to divide PTB-XL data into training and testing sets for cross validation.

## Data Acquisition 
1. The waveform data was automatically trimmed to 10 seconds segments. The original sampling frequency was 400 Hz.
2. 12 leads means (I,II,III,AVL,AVR,AVF,V1–V6).



