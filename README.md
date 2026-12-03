# TUFF
Adaptive Security Toolkit - Python Cybersecurity Project
# TUFF – Adaptive Security Toolkit

**TUFF** is a Python-based educational cybersecurity toolkit developed to demonstrate system information detection, hardware classification, file detection and password strength analysis.

## Features

- **System Information:** Detect operating system, CPU, RAM and disk information.
- **Hardware Classification:** Classify system resources into HI-TECH, BALANCED and CONSTRAINED modes.
- **Password Strength Demo:** Demonstrate basic password-strength analysis using sample text.
- **RockYou Detection:** Check whether the RockYou text or compressed file is available.
- **GZ File Detection:** Identify `.gz` compressed files by checking their path and extension.

## Technologies Used

- Python 3
- Kali Linux
- Git
- GitHub

## Requirements

- Python 3.9 or later
- Kali Linux or a compatible Linux environment
- Git (for cloning the repository)

## Installation

Clone the repository:

```bash
git clone https://github.com/bhuriyak984-droid/TUFF.git
```

Move into the project directory:

```bash
cd TUFF
```

## How to Run

Start TUFF using:

```bash
python3 TUFF.py
```

## Main Menu

```text
[1] System Information
[2] Hardware Classification
[3] Password Strength Demo
[4] RockYou File Detection
[5] GZ File Detection
[6] Exit
```

## Project Structure

```text
TUFF/
│
├── TUFF.py
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
└── modules/
    ├── __init__.py
    ├── system_info.py
    ├── password_demo.py
    ├── rockyou_check.py
    └── gz_detector.py
```

## Usage Disclaimer

TUFF is developed for educational purposes and authorized security testing.

Use sample data for password-strength demonstrations. The toolkit does not perform login attempts or credential attacks.

## Developer

**Kamal Bhuriya**

Project: TUFF v1.0

**Thank you for visiting TUFF!**
