# Linux_Assignment_HeroVired

Problem Statement:
 Rahul, a Senior DevOps engineer at TechCorp, needs to set up and manage development environments for two new developers, Sarah and Mike. The setup must ensure proper system monitoring, user management, troubleshooting capabilities, and automated backup procedures. As a Fresher DevOps Engineer, you are assisting Rahul in implementing a secure, monitored, and well-maintained development environment that meets the organization’s operational and security standards. Additionally, Sarah and Mike are tasked with setting up automated backups for their respective web servers. 
Task 1: 
System Monitoring Setup Install and configure htop or nmon to monitor CPU, memory, and processes, using df and du for disk usage tracking, and identifying resource-intensive processes. Proper logging of system metrics and clear documentation of the setup are essential.

 Install Monitoring Tools:





Check Disk Space:

df = disk filesystem usage.
-h = human-readable format (shows sizes in GB/MB).
Helps identify if any filesystem is running out of space

Check Directory-Level Disk Usage:


du = disk usage.
-s = summarize (don’t list every subdirectory).
-h = human-readable format.
/var/log is where system logs usually grow; helps identify heavy directories.

Enable System Metrics Logging:



Write the script 



Make it executable:



Schedule Automatic Monitoring:



Verify Logs


Task 2: 
User Management and Access Control Evaluation includes creating user accounts for Sarah and Mike with secure passwords, setting up isolated directories with appropriate permissions, and enforcing a password policy with expiration and complexity. Detailed documentation of user management steps is required.

Create Both User:



adduser → creates a new user with a home directory, shell, and prompts for a password.


Verify User:


Assign Secure Permissions:



Create Developer Workspace Folders:



mkdir -p → creates directories if they don’t exist.
chown → assigns ownership to each user.
chmod 750 → user has full access, group has read/execute, others have none.

Verify Workspace:



Check current password status:


Set password expiration (e.g. 60 days)



-M 30 → password expires after 60 days
-m 7 → minimum 7 days before changing again
-W 5 → 5-day warning before expiry

Verify again:


Enforce Password Complexity:


minlen=10 → minimum 10 characters
dcredit=-1 → requires at least one digit
ucredit=-1 → requires at least one uppercase letter
lcredit=-1 → requires at least one lowercase letter
ocredit=-1 → requires at least one special character

Force Password Reset on First Login:



-e → expire the password immediately; users must change it next login.


Task 3:


 Backup Configuration for Web Servers Configure automated backups for Apache (/etc/httpd/, /var/www/html/) and Nginx (/etc/nginx/, /usr/share/nginx/html/), scheduling cron jobs to run every Tuesday at 12:00 AM, using the correct naming convention for backup files, and verifying backup integrity. Proper documentation and logs are necessary. Overall Report and Presentation The report should clearly summarize implementation steps and challenges, including relevant screenshots or terminal outputs demonstrating task completion.

Define Backup Directories:



Create Backup Script:




Make Script Executable:



Test manually:



Check log file:



Schedule Cron Job:





Verify Backup Integrity:


Test contents of a backup:



