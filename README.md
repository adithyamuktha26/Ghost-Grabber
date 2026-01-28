

---- GhostGrabber ---

GhostGrabber is a cybersecurity tool designed for stealthy data collection and exfiltration on all Bash-based Linux distributions, including Kali and Ubuntu. It uses advanced obfuscation to gather system info and user data undetected, uploading it securely to a specified server. This tool is intended for educational and authorized security testing only.

 Features:
- Stealthy data collection of system information
- Operates on all Bash-based Linux distributions
- Uses advanced obfuscation techniques
- Securely uploads gathered data to a specified server
- Includes optional installation and configuration of OpenSSH and Apache2
- Maintains a persistent SSH tunnel for secure communication

 Installation and Usage:-

Prerequisites:-
- A Bash-based Linux distribution (e.g., Kali, Ubuntu)
- sudo privileges

Script Description:-
This script installs and configures OpenSSH and Apache2 if they are not already present, gathers various system information, and uploads it to a specified server. It also maintains a persistent SSH tunnel for secure data exfiltration.

Script Breakdown:-
1. Install OpenSSH server if not available.
2. Start the OpenSSH service.
3. Install Apache2 (optional).
4. Remove default `index.html (optional).
5. Gather system information:
    - Username
    - Network interfaces
    - Process list (top)
    - Disk information
6. Write the information to the specified file.
7. Start and enable Apache web server.
8. Maintain a persistent SSH tunnel.

Usage Instructions:-
1. Clone the repository:
   ```sh
   git clone https://github.com/yourusername/GhostGrabber.git
   cd GhostGrabber
   ```
2. Make the script executable:
   ```sh
   chmod +x ghostgrabber.sh
   ```
3. Run the script:
   ```
   bash ./ghostgrabber.sh
   ```
   - If no output file is specified, the default is `/var/www/html/userinfo.txt`.

Important Notice:
GhostGrabber is intended solely for educational purposes and authorized security testing. Unauthorized use of this tool can lead to severe legal consequences. Always ensure you have explicit permission before deploying this script on any system.

License 
This project is licensed under the MIT License.
Disclaimer: The provided script and instructions are for educational and authorized testing purposes only. Unauthorized use is strictly prohibited and may be illegal. Always obtain proper authorization before using this tool.
