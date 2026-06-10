# NetGuard — Network Security Dashboard

A Python/Flask web app that performs real-time Nmap network scans and displays results in a clean, hacker-style dashboard.

## Features
- 3 scan modes — Basic, OS Detection, Vulnerability
- Live dashboard showing open ports, services, versions and OS fingerprint
- Tested on Metasploitable2 in a real lab environment

## Installation

```bash
git clone https://github.com/israels-ux/NetGuard.git
cd NetGuard
pip install -r requirements.txt
sudo python app.py
```

Then open http://127.0.0.1:5000

> For educational use only. Always scan systems you own or have permission to test.
