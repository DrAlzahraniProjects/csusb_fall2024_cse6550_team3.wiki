## About BSCE

Burp Suite Community Edition is a powerful, free tool for web application security testing, developed by PortSwigger. It is designed for penetration testers, ethical hackers, and developers to identify and investigate vulnerabilities in web applications. Though limited compared to the Professional version, the Community Edition still provides essential features for learning and testing. Here's a detailed explanation of its features and how it is used:

### Overview of Burp Suite

   Burp Suite is essentially an integrated platform for performing security testing of web applications. It operates as an intercepting proxy, sitting 
   between a web browser and the web application, capturing and modifying traffic between the two. The tool provides a variety of functionalities that 
   help testers identify security flaws in web applications.

### Main Features of Burp Suite Community Edition

1. **Intercepting Proxy**: 

   The core feature of Burp Suite is its ability to act as an intercepting proxy between the user's browser and the web application. It intercepts 
   requests sent by the browser to the server and the responses sent by the server back to the browser. This allows testers to:

   * View and modify HTTP/S requests and responses.
   * Manipulate input parameters and cookies to see how the application handles modified data.
   * Understand the flow of data and identify potential vulnerabilities.

2. **Repeater**: 

   Allows users to manually craft and replay HTTP requests with various parameters, testing for issues like injection vulnerabilities and authentication 
   bypasses.
   
3. **Intruder (Limited in Community Edition)**: 

   The Intruder tool allows testers to automate attacks by sending multiple payloads to a specific request, helping to test for vulnerabilities such as 
   brute-force attacks, parameter tampering, and injection attacks. In the Community Edition, this feature has limitations in terms of speed and 
   automation.

4. **Decoder**: 

   Burp Suite includes a decoder that helps with the manual decoding and encoding of data. Testers can use this tool to analyze and manipulate encoded 
   data such as URL encoding, Base64 encoding, and hexadecimal.

5. **Comparer**: 

   The Comparer tool allows users to visually compare two pieces of data, which is useful for detecting subtle differences between requests or responses 
   that might point to security issues.

6. **Sequencer**: 

   This tool analyzes the randomness of tokens, such as those used in session management, to detect vulnerabilities in session handling mechanisms.

7. **Extensibility**: 

   Burp Suite Community Edition supports the use of plugins and extensions. Although some advanced features are restricted to the Professional version, 
   users can install third-party extensions from the BApp Store, Burp Suite’s official extension repository. These extensions can extend the 
   functionality of the Community Edition by adding extra tools or features that aren’t natively available.



## Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)


## Installation

   Follow the steps to install Burp Suite Community Edition in your PC.

### For macOS:

1. Download: Visit the PortSwigger website (https://portswigger.net/burp/communitydownload) and download the macOS installer (.dmg file).

2. Mount the Image: Double-click the downloaded .dmg file to mount it.

3. Drag and Drop: Drag the Burp Suite icon to the "Applications" folder.

4. Launch: Open "Applications" and double-click the Burp Suite icon to start the application

### For Windows:

1. Download: Visit the PortSwigger [Community Download](https://portswigger.net/burp/communitydownload) page and download the Windows installer (.exe 
   file).

2. Install: Double-click the downloaded .exe file and follow the on-screen instructions.

3. Launch: Once installed, start Burp Suite from the Start menu.

### For Linux:

1. Download: Visit the PortSwigger website and download the Linux installer (.jar file).

2. Make Executable: Open a terminal and use the following command to make the .jar file executable:

```bash
chmod +x burpsuite_community.jar
```
3. Run: Run the following command to start Burp Suite:

```bash
java -jar burpsuite_community.jar
```

**NOTE:** Once installed, ensure your browser is configured to work with Burp Suite by setting the proxy to 127.0.0.1:8080, then navigate to http://localhost:5003/team3 for local web application testing.

## Configuration

  After completion of installation, you need to configure Burp Suite to use its features.

### Proxy Configuration:

**1. Launch Burp Suite.**

* When you start Burp Suite, you are presented with several options for managing project files. These project files help you save and organize your work, 
  such as intercepted requests, scan results, and configuration settings. 

* Select 'Temporary Project' since this is the only option in the Community Edition

![BSCE 1](https://github.com/user-attachments/assets/c60d3f55-f3ca-4e2e-bdab-b1cba66840de)

  Fig :1 When you launch Burp Suite, select the 'Temporary Project' option in the initial setup window

**2. Start burp suite**

1. **Choosing Default for Simplicity**:

* In most cases, especially when using the Community Edition for smaller projects or when you’re just getting started, you won’t have any special 
  configurations to load. Therefore, the default settings are ideal because they:

* Get you up and running with minimal effort.

* Are perfectly sufficient for intercepting traffic and performing basic security testing tasks.

2. **Starting Burp Suite**:

* After selecting your desired configuration (which, in this case, is the default settings):

* Click the Start Burp button.

* Burp Suite will initialize all the necessary tools and settings according to the selected configuration.

* Once Burp Suite finishes starting up, the main interface will open, and you’ll be taken to the Dashboard tab. From here, you can start using Burp’s 
  tools (like Proxy, Repeater, and Intruder) to capture and manipulate web traffic, search for vulnerabilities, and more.

![BSCE 2](https://github.com/user-attachments/assets/79fcb372-e8a5-4e6d-9a21-8bb785e49ca6)

  Fig :2 Using the burp defaults

**3. Dashboard**

* The Burp Suite Dashboard is the main hub for managing various aspects of your security testing activities.

* It provides a centralized overview of the testing process, including live activity monitoring, scanning progress, task management, and issues 
  identified during testing. 

* While the Community Edition of Burp Suite provides a more limited version of the Dashboard compared to the Professional Edition, it is still an 
  essential part of the interface for web application security testing.


![BSCE 3](https://github.com/user-attachments/assets/63630929-bc47-4303-8e3f-9e7896bfc726)

  Fig :3 Burp suite dash board


**4. Proxy settings**

1. Selecting a Project Type: Outline that only the “Temporary Project” option is available in the Community Edition.

2. Choosing Default Settings: Mention that this setting is ideal for basic tests.

3. Starting the Proxy: Step-by-step guide on using the Proxy tab and listener configurations.

  * Go to the Proxy tab and select proxy settings.


![BSCE 4](https://github.com/user-attachments/assets/b3925c4c-8174-48ea-b4a2-b19c3f70c44f)

  Fig :4 proxy settings



**5. Updating port**

* In the Proxy tab, go to the Options sub-tab, where you can configure the settings for Burp’s intercepting proxy.

* The Options tab contains settings that control how Burp Suite’s proxy server behaves, including the following:

 **A. Proxy Listeners**

  This section lists all of the network interfaces on which Burp Suite’s proxy server is listening for incoming traffic. By default, Burp Suite sets up a 
  proxy listener on:

* To start intercepting requests for http://localhost:5003/team3, ensure Burp Suite is set up as a proxy for 127.0.0.1:8080. Once configured, visit 
  http://localhost:5003/team3 in your browser.

* 127.0.0.1:8080 (the loopback address on port 8080).
    * 127.0.0.1 refers to the local machine (i.e., Burp Suite is only accepting connections from your own machine).
    * 8080 is the default port Burp uses to listen for HTTP traffic.

    The listener is the “bridge” between your browser (or HTTP client) and the target web server. It intercepts all requests coming from your browser 
    before they are sent to the server, and it captures all responses from the server before they are displayed in the browser.

* To view or modify the listener settings:
   * In the Proxy Listeners section, click on the existing listener (127.0.0.1:8080).
   * You can modify the Interface (network address) and Port number, but for most testing, the default 127.0.0.1:8080 settings are sufficient.

    If you want Burp to listen on a different port or accept traffic from other machines (for instance, if you're testing mobile apps or other devices), 
    you can add or edit a listener:

* Click Add to create a new listener.

* Choose a new IP address (interface) or port.

 **B. Interception Rules**

  This section allows you to define rules that determine what traffic gets intercepted by Burp Suite. By default, Burp intercepts all HTTP/S traffic, but 
  you can configure interception rules to filter out specific requests or responses.

* Intercept client requests based on URL or method: For example, you can set Burp to only intercept traffic for certain domains or block requests with 
  certain file types like .css, .png, or .js.

* Intercept server responses: You can configure Burp to intercept responses that match specific conditions (e.g., based on content type or status code).

  If you're testing a large web application and don’t want to intercept every request, you can configure these rules to reduce noise and focus on 
  specific traffic that is relevant to your testing.

![BSCE 5](https://github.com/user-attachments/assets/6eb6225b-d1e4-49b8-837b-af82b32a21e1)

  Fig :5 Updating the port



**6. Configure your browser to use Burp as a proxy:**

   * Boot inside your Firefox browser and go to Options.

   * There, in the General tab, scroll down to the Network Settings and hit the Settings button.

   * Over in the Connection Settings, opt the Manual proxy configuration and type in the IP address as 127.0.0.1 with the port as 8080.

   * Select “Also use this proxy for FTP and HTTPS” checkbox:


![BSCE 6](https://github.com/user-attachments/assets/2aeddd9f-189a-4163-bc8f-e9fed334883c)

  Fig :6 Changing ports of http and https


* We can thus now capture the HTTP traffic, but wait, what about the HTTPS one? Although we’ve configured the proxy for that too, but still our burp 
  would not intercept the HTTPS Requests.

* Thereby, in order to capture such traffic, we need to establish trust between Burp, the target’s web application and the client’s browser. And for 
  this, we need to install the PortSwigger’s certificate as a trusted authority within the browser


**7. SSL Certificate Installation:**

* Since Burp Suite intercepts HTTPS traffic, it uses a Certificate Authority (CA) certificate. Installing Burp’s CA certificate into your browser 
  establishes trust between Burp and the browser for encrypted traffic.

**Installing Burp’s CA certificate:**

* You’ll need to install Burp’s CA certificate into your browser to avoid SSL/TLS warnings. Once installed, your browser will trust Burp as a valid proxy 
  for secure traffic.

* You can download the certificate by visiting http://burp in your browser while Burp Suite is running, or navigate to the Options tab and click on the 
  Import/export CA certificate button.

**CA certificate management:** 

  You can also configure how Burp handles certificates, including generating new CA certificates or using a custom CA certificate (useful in cases where 
  you want to use your own certificate for testing).
__

![BSCE 7](https://github.com/user-attachments/assets/cf1de791-c733-4719-a555-80fd1fb8da47)

Fig :7 Downloading CA certificate form browser


**8. View certificates**

* Back into the options section in firefox, click Privacy & Security on the left-hand side, and scroll down to Certificates Click the View Certificates… 
  button in order to add up the downloaded certificate.


![BSCE 9](https://github.com/user-attachments/assets/a91cb1f0-24f3-4324-92a8-c99eadaed0ca)

  Fig :8 view certificates

**9. Importing the certificates**

* Move to the Authorities tab, click Import and thus select the downloaded Burp CA certificate file.

![BSCE 10](https://github.com/user-attachments/assets/daeb053f-48ca-4897-ad34-c49c56fd1b4c)

  Fig :9 Importing CA certificate

**10. Trusting the CA certificates**

* As soon as the certificate loads up, a dialogue box will get prompted up, there, check the Trust this CA to identify websites box, and fire up the OK 
  button, in order to finish the configuration.

![BSCE 11](https://github.com/user-attachments/assets/0e993f06-777c-4b21-b09e-c22b57351143)

  Fig :10 Trusting CA to identify websites



## Implementation

  Burp Suite provides various features for web application testing. Here are some essential functionalities:

### Intercepting Requests:

* As you proceed with the configuration, focus specifically on the requests from http://localhost:5003/team3 that Burp Suite will intercept. This ensures 
  you're testing a real local web application environment

* Intercepting Requests in Burp Suite

  Intercepting requests in Burp Suite allows you to examine, modify, and replay HTTP(s) traffic between your computer and the target web application. 
  This is a fundamental feature for web application security testing.

* Here's how to intercept requests:

1. Ensure Intercept Mode is Enabled:

* In the Burp Suite interface, go to the Proxy tab.
* Make sure the "Intercept HTTP requests" option is checked.

![BSCE 8](https://github.com/user-attachments/assets/c1fa3f16-fdd4-4ca9-ac82-f1920396fbec)

  Fig :11 Intercept on


2. Start Browsing:

* Open your web browser and navigate to the target website.

![BSCE 11](https://github.com/user-attachments/assets/5f8ca9e1-327a-4339-b5bf-1e2e1050f161)

  Fig:12 Open browser

* In this we’ll focus on testing vulnerabilities on http://localhost:5003/team3, a local test environment. This will help you familiarize 
   yourself with Burp Suite's Community Edition features while targeting a local application.


![BS 1](https://github.com/user-attachments/assets/e15af65d-d9ad-4878-8b31-3e9d4b225187)

  Fig :13 entering of website


3. View Intercepted Requests:

* Burp Suite will intercept all HTTP(s) requests and display them in the Proxy tab. You can see the request method, URL, headers, and body.

![BS 2](https://github.com/user-attachments/assets/41d2742a-bba0-4880-95d7-df6725cb3f85)

  Fig :14 intercepted request

4. Forward Requests:

* Click Forward to allow the requests to pass through while monitoring the traffic and select http history option

![BS 3](https://github.com/user-attachments/assets/917861e6-cdce-4c4c-8fc2-d2c6258fd2d9)
  
 Fig :15 Forwarding the intercepted request

## Usage

### Using Repeater for Testing WebSocket Vulnerabilities

* For WebSocket testing, use the specific URL http://localhost:5003/team3. Modify headers like Origin, Host, and Referer to see how the application 
  responds to unauthorized WebSocket connections.

* By sending requests to http://localhost:5003/team3, Burp Suite will capture the traffic and allow you to analyze WebSocket vulnerabilities specific to 
  this local application.

* When using Burp Suite's Repeater, focus on modifying HTTP requests targeting http://localhost:5003/team3. This includes testing for SQL injection, 
  Cross-Site Scripting (XSS), and other vulnerabilities common in web applications.

 Step 1: Select a WebSocket request to test for vulnerabilities by sending it to the Repeater tab.

![BS,4](https://github.com/user-attachments/assets/9ac992e8-9390-4ab3-a135-6cd2fce31720)

 Fig :16 selecting webstock request

 * The request is attempting to upgrade the connection to a WebSocket.
 * We focus on testing how the server responds to unexpected modifications in Host, Connection, Sec-WebSocket-Key, Sec-WebSocket-Version and Origin.

 Step 2: In Repeater, modify headers.

 * Origin Header: Changing this header helps test if the server restricts connections based on the origin, enhancing security against CSWSH.

 * Host:changing the host from 5003 to 5002.

 * Referer: The http link changes from 5003 to 5002

![BS 5](https://github.com/user-attachments/assets/b3ab5388-55bf-4439-bac2-f6604609ba46)

 Fig :17 Selected request


Step 3: Click "Send" to observe server response and verify if connections from unauthorized origins are blocked.

![BS 6](https://github.com/user-attachments/assets/172bb534-4919-4ef4-a0bc-cd1f011ce8d0)

 Fig :18 Modified request


Step 4: Response from the server will be displayed at the right side

![BS 7](https://github.com/user-attachments/assets/9071821c-26e0-41cf-b779-c8b733993ebb)

 Fig :19 Response from server


 * The response we received is http requests is not correct, It prevents WebSocket connections from unauthorized origins

 * The server is blocking WebSocket requests from any origins that aren't the anticipated one.

 * This is a form of protection against Cross-Site WebSocket Hijacking (CSWSH), ensuring that only WebSocket requests from allowed origins can establish 
   a connection

Step 5: Original request response

![BS 8](https://github.com/user-attachments/assets/ab1486e2-01ee-4912-8579-09a3bcabd720)

 Fig :20 response for original request

## Troubleshooting

**Unable to Launch Burp Suite**

 * Verify Java is installed.

```bash
 java -version
```

**SSL/TLS Certificate Error**

 * SSL/TLS Issues: "If you encounter SSL/TLS certificate issues when intercepting traffic for http://localhost:5003/team3, ensure that you’ve correctly 
   installed Burp Suite’s CA certificate in your browser, as this can prevent SSL errors.

**Localhost Connectivity Issues** 

 * If Burp Suite isn't intercepting traffic from http://localhost:5003/team3, verify that your browser is configured to use Burp Suite as a proxy 
   (127.0.0.1:8080). Ensure that there are no firewall or network configurations blocking the connection."

**High CPU Usage**

 * Reduce threads in Burp Suite settings
     *Go to Settings > Project Options > Connections > Reduce threads.

## Resources

1. Official Burp Suite Documentation: bash (https://portswigger.net/burp/documentation)

2. Burp Suite Community Forum: bash (https://community.portswigger.net/)

3. Burp Suite Tutorials: bash (https://portswigger.net/web-security)




