# Denial of Service (DoS) Protection

## Table of Contents
1. [Introduction](#introduction)
2. [DoS Protection Policy](#dos-protection-policy)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Implementation](#implementation)
6. [Usage](#usage)
7. [Troubleshooting](#troubleshooting)
8. [Conclusion](#conclusion)

---

## Introduction

Denial of Service (DoS) attacks overwhelm a target system with a flood of illegitimate requests, preventing legitimate users from accessing services. This project aims to provide an implementation guide for protecting applications from DoS attacks using **rate limiting**, **IP blacklisting**, **traffic filtering**, and **monitoring**.

## DoS Protection Policy

Our protection strategy includes:
- **Rate Limiting**: Limiting the number of requests allowed within a given time frame.
- **IP Blacklisting**: Blocking repeat offenders or malicious IP addresses.
- **Traffic Filtering**: Filtering abnormal or malicious traffic patterns.
- **Monitoring and Logging**: Keeping track of suspicious activities for real-time response.

---

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/dos-protection.git
cd dos-protection
```

### 2. Install Dependencies

Depending on the technology used, install the required libraries. Here are examples for Python and firewall tools:

#### For Python with Flask:
```bash
# Install Flask and Flask-Limiter
pip install flask flask-limiter
```

#### Network Security Tools:
- **`iptables`**: Used for configuring firewall rules.
- **`Fail2Ban`**: Monitors logs and bans suspicious IPs.

##### Install `iptables`:
```bash
sudo apt-get install iptables
```

##### Install `Fail2Ban`:
```bash
sudo apt-get install fail2ban
```

---

## Configuration

### Rate Limiting Configuration

Rate limiting helps control the number of requests from each IP address, preventing a DoS attack by throttling requests.

### Example: Flask with `flask-limiter`
```python
from flask import Flask
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

app = Flask(__name__)

# Set up rate limiter
limiter = Limiter(
    app,
    key_func=get_remote_address,  # Use remote IP address to limit
    default_limits=["100 per minute"]  # Default limit for all routes
)

@app.route("/api")
@limiter.limit("50 per minute")
def api():
    return "This is a rate-limited API endpoint"

if __name__ == "__main__":
    app.run()
```

This configuration limits the `/api` endpoint to 50 requests per minute from a single IP address.

### IP Blacklisting Configuration

To block repeat offenders, you can use `iptables` to blacklist specific IP addresses:
```bash
# Block a specific IP address
sudo iptables -A INPUT -s 192.168.0.1 -j DROP

# Verify the blocked IPs
sudo iptables -L
```

To block an IP after repeated failed attempts, you can use `Fail2Ban`.

#### Example: Configure `Fail2Ban` for SSH:
Edit the `jail.local` file to set up rules for blocking IPs after failed login attempts:
```bash
sudo vim /etc/fail2ban/jail.local
```

Add the following configuration to block IPs after 3 failed SSH login attempts:
```ini
[sshd]
enabled = true
maxretry = 3
bantime = 3600
findtime = 600
logpath = /var/log/auth.log
```

### Traffic Filtering Configuration

Deep packet inspection tools like `Suricata` can help filter suspicious traffic patterns.

#### Installing `Suricata`:
```bash
sudo apt-get install suricata
```

#### Running `Suricata` for Real-time Traffic Filtering:
```bash
sudo suricata -c /etc/suricata/suricata.yaml -i eth0
```

This inspects the traffic in real-time and blocks abnormal or malicious traffic.

---

## Implementation

### Step 1: Implementing Rate Limiting in Flask
Here’s how you can implement rate limiting in Flask to protect against DoS attacks:
```python
from flask import Flask
from flask_limiter import Limiter

app = Flask(__name__)
limiter = Limiter(app, key_func=lambda: request.remote_addr)

@app.route("/data")
@limiter.limit("100 per minute")
def get_data():
    return "This route is protected with rate limiting."

if __name__ == "__main__":
    app.run()
```

### Step 2: Configuring Firewall Rules
For higher-level DoS protection, you can configure firewall rules using `iptables`:
```bash
# Block traffic from malicious IP
sudo iptables -A INPUT -s 203.0.113.45 -j DROP
```

### Step 3: Logging and Monitoring
To protect services such as SSH from brute-force attacks, use `Fail2Ban` to monitor log files and ban suspicious IPs:
```bash
sudo service fail2ban start
```

Configure the `jail.local` file to monitor services like SSH or HTTP and automatically block malicious IPs after several failed attempts.

---

## Usage

After configuring your application and the security tools, you can run your Flask application and the firewall services.

1. **Run your Flask app**:
   ```bash
   python app.py
   ```

2. **Ensure `Fail2Ban` and `Suricata` are running**:
   ```bash
   sudo service fail2ban start
   sudo suricata -c /etc/suricata/suricata.yaml -i eth0
   ```

Now your application is equipped to handle potential DoS attacks with rate limiting, IP blacklisting, and traffic filtering.

---

## Troubleshooting

- **Rate Limiting Issues**: If legitimate users are being blocked, adjust the limits in the Flask application or check the logs to see the reason for blocking.

- **Firewall Not Blocking IPs**: Ensure that your `iptables` rules are correctly configured. Use `sudo iptables -L` to list current rules.

- **Fail2Ban Not Working**: Verify that the service is running and check the logs for any errors. Ensure the correct log paths are set in the `jail.local` configuration.

- **Suricata Performance**: If Suricata impacts performance, consider optimizing its configuration and adjusting resource limits.

---

## Conclusion

This project provides a layered approach to protecting web applications and services from DoS attacks by combining rate limiting, IP blacklisting, traffic filtering, and logging. Proper configuration of these tools can help safeguard your infrastructure against various forms of malicious activity.
```

### Changes Made:
1. **Table of Contents**: Added for easy navigation.
2. **Configuration Section**: Clearly outlines how to configure rate limiting, IP blacklisting, and traffic filtering.
3. **Usage Section**: Provides guidance on how to run the application and security tools.
4. **Troubleshooting Section**: Lists common issues and solutions.
5. **Consistency and Clarity**: Improved formatting and consistency for a more professional look. 

Feel free to modify any part according to your preferences!