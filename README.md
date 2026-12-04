# ThreatFlare

**ThreatFlare** acts as an automated warning signal for your infrastructure.
Instead of keeping local server logs isolated, ThreatFlare reads raw log configurations (such as SSH auth logs or Nginx access records), extracts indicators of compromise (IoCs), and shoots a data "flare" directly to crowd-sourced security platforms.

ThreatFlare searches the target file for any IP addresses, then utilizes the AbuseIPDB API in order to scan for malicious hosts. It will then generate a report containing the information of every IP detected.

## Technologies Used
* Python 3.14+
* Sushi AI server
* AbuseIPDB API
* `requests` & `python-dotenv`

## Features
* ThreatFlare reads the contents of the input file and stores them as a string, giving it compatibility with most file types. 
* ThreatFlare includes both local and AI search modes, allowing it to be run even without a connection to the ISU network.
* AbuseIPDB API is used to check IP addresses reputation and other information.
* A report is saved to a file and printed into the terminal.

## Prerequisites
* **Python 3.14** or higher
* **Poetry** (optional, if using Poetry to manage dependencies)
* An **AbuseIPDB API key**
* A connection to the **ISU network** (required only for `-ai` mode)
* ISU Sushi Server Account and API Key (required only for `-ai` mode)

## Installation & Setup

1. Clone the repository and navigate to the project folder:
   ```bash
   git clone https://github.com/linuxav/IT-360-SIEM-Forensics-Final-Project.git
   cd IT-360-SIEM-Forensics-Final-Project
   ```

2. Choose **one** of the following methods to install dependencies:

### Option A: Using Poetry
1. Install the required packages without installing the root project package:
   ```bash
   poetry install --no-root
   ```

### Option B: Standard Installation (venv + pip)
1. Create and activate a Python 3.14+ virtual environment:
   ```bash
   python3.14 -m venv .venv
   source .venv/bin/activate
   ```
   *(On Windows PowerShell, activate with `.\.venv\Scripts\Activate.ps1`)*

2. Install the project dependencies from `pyproject.toml`:
   ```bash
   pip install -e .
   ```

## Usage
*(Note: `testfile.txt` is a sample input file included to verify the code is working, replace it with the path to your own log file.)*

### Running with Poetry
* **Local mode:**
  ```bash
  poetry run python threatflare/ThreatFlare.py testfile.txt -local
  ```
* **AI mode** *(requires ISU network connection)*:
  ```bash
  poetry run python threatflare/ThreatFlare.py testfile.txt -ai
  ```

### Running with Standard Python (venv activated)
* **Local mode:**
  ```bash
  python3 threatflare/ThreatFlare.py testfile.txt -local
  ```
* **AI mode** *(requires ISU network connection)*:
  ```bash
  python3 threatflare/ThreatFlare.py testfile.txt -ai
  ```
