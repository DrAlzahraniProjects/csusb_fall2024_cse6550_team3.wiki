Here’s the complete guide for your GitHub Wiki page, covering how to generate the ZAP report along with your command details, key findings, and recommendations:

---

## ZAP Vulnerability Assessment Report

This page provides a step-by-step guide on how to perform a ZAP (OWASP Zed Attack Proxy) vulnerability scan on our application, along with the key findings and recommendations based on the scan results.

---

### How to Generate the ZAP Report

1. **Clone the GitHub Repository**
   Clone the project repository and navigate to the project directory:
   ```bash
   git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3.git
   cd csusb_fall2024_cse6550_team3
   ```

2. **Pull the ZAP Docker Images**
   Pull the ZAP Docker images from both GitHub Container Registry and Docker Hub:
   ```bash
   docker pull ghcr.io/zaproxy/zaproxy:stable
   docker pull zaproxy/zap-stable
   ```
![1](https://github.com/user-attachments/assets/6e18e384-d054-4c49-b5ea-f9dab1db8275)
![2](https://github.com/user-attachments/assets/17fe393f-9d61-4e69-8c1e-23ef5f90a437)


3. **Build the Application Docker Image**
   Build the Docker image for the application:
   ```bash
   docker build -t team3-app .
   ```

4. **Run the Application**
   Start the application with the necessary environment settings:
   ```bash
   docker run --env-file .env -p 5003:5003 -p 6003:6003 team3-app
   ```
   This command launches the application on `http://localhost:5003/team3/`.

5. **Run the ZAP Scan**
   - Open a new terminal window and execute the following ZAP scan command:
     ```bash
     docker run -v D:\csusb_fall2024_cse6550_team3:/zap/wrk -t zaproxy/zap-stable zap-full-scan.py -t http://host.docker.internal:5003/team3/ -r /zap/wrk/zap_report.html
     ```
   - **Explanation of the Command**:
     - **`-v D:\csusb_fall2024_cse6550_team3:/zap/wrk`**: Maps your local directory to the ZAP container so the report is saved on your local machine.
     - **`-t http://host.docker.internal:5003/team3/`**: Targets the application URL for the scan.
     - **`-r /zap/wrk/zap_report.html`**: Specifies where the report will be saved.
![image](https://github.com/user-attachments/assets/9eb398ce-f6d0-47f7-baad-d897342785ab)

6. **Review the ZAP Report**
   - After the scan completes, locate the `zap_report.html` file in your directory:
     ```plaintext
     D:\csusb_fall2024_cse6550_team3\zap_report.html
     ```
   - Open this file in a browser to review any identified security issues.

---

### Key Findings from ZAP Scan

#### Medium Risk Alerts
- **Content Security Policy (CSP) Header Not Set**: The lack of a CSP header makes the application more susceptible to XSS attacks.
- **HTTP Only Site**: The application is accessible over HTTP instead of HTTPS.
- **Missing Anti-clickjacking Header**: An anti-clickjacking header protects against clickjacking attacks by preventing unauthorized framing.

#### Low Risk Alerts
- **Permissions Policy Header Not Set**: Limits access to certain browser features (like microphone or camera).
- **Server Leaks Version Information**: The "Server" HTTP response header reveals information about the server, which could aid attackers.
- **X-Content-Type-Options Header Missing**: Prevents MIME-type sniffing, helping to protect against content-type misinterpretation.

---

### Recommendations

1. **Set Security Headers**:
   - Add **Content-Security-Policy**, **X-Frame-Options**, and **X-Content-Type-Options** headers to the server configuration.
   - Include the **Permissions-Policy** header to control browser feature access.

2. **Enforce HTTPS**:
   - Configure SSL/TLS to enforce HTTPS on your server. Tools like [Let's Encrypt](https://letsencrypt.org/) can provide free SSL certificates.

3. **Suppress Server Version Information**:
   - Configure the web server to hide version information in the "Server" header to avoid exposing server details.

4. **Implement Cache Control for Sensitive Content**:
   - Use headers such as `Cache-Control` and `Pragma` to prevent sensitive content from being cached.

---

### Full ZAP Report

you can see from the Github homepage.  

---

This setup provides a detailed guide for generating, interpreting, and addressing the ZAP scan results. Let me know if you need any further customizations for your Wiki page!