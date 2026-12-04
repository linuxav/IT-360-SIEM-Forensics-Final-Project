# ThreatFlare

**ThreatFlare** acts as an automated warning signal for your infrastructure.
Instead of keeping local server logs isolated, ThreatFlare reads raw log configurations—such as SSH auth logs or Nginx access records—extracts indicators of compromise (IoCs), and shoots a data "flare" directly to crowd-sourced security platforms.

ThreatFlare searches the target file for any IP addresses, then utilizes the AbuseIPDB API in order to scan for malicious hosts. It will then generate a report containing the information of every IP detected.

## Technologies Used
* Python
* Sushi AI server
* AbuseIPDB API

## Features
* ThreatFlare reads the contents of the input file and stores them as a string, giving it compatibility with most file types. 
* ThreatFlare includes both local and AI search modes, allowing it to be run even without a connection to the ISU network.

## Prerequisites
List anything the user needs installed before running the project (e.g., Python 3.10+, Java 17).

## Installation & Setup
1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Navigate to the project folder:
   ```bash
   cd repository-name
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage
To run ThreatFlare in local mode, use the following:
```bash
python3 ThreatFlare.py testfile.txt -local
```
To run ThreatFlare in AI mode, use the following:
```bash
python3 ThreatFlare.py testfile.txt -ai
```
AI mode requires a connection to the ISU network. If you do not have a connection, utilize local mode instead.
