# AWS EC2 Web Server Deployment and Management

## Project Overview

This project involved deploying, configuring, monitoring, and managing a web server using Amazon Web Services (AWS) Elastic Compute Cloud (EC2).

The objective was to gain hands-on experience with cloud infrastructure, virtual server configuration, network security, system monitoring, and resource management.

Using an Amazon Linux 2023 EC2 instance, I deployed and configured an Apache HTTP Server, established web connectivity through security group rules, monitored instance health, modified compute and storage resources, and tested termination protection.

Throughout the project, I also applied troubleshooting and problem-solving skills to investigate and resolve a web connectivity issue.
## Technologies Used

| Technology | Purpose |
|---|---|
| Amazon EC2 | Provisioned and managed a virtual cloud server |
| Amazon Linux 2023 | Operating system running on the EC2 instance |
| Apache HTTP Server | Installed and configured to host a webpage |
| Amazon CloudWatch | Reviewed instance monitoring metrics |
| Amazon EBS | Managed the instance's attached storage volume |
| AWS Security Groups | Configured inbound network access for HTTP traffic |
| Linux User Data | Automated Apache installation and initial web server configuration |
| Visual Studio Code | Created and edited project documentation |
| GitHub | Version control and project portfolio hosting |
## Project Objectives

The primary objectives of this project were to:

- Launch and configure an Amazon EC2 instance using Amazon Linux 2023.
- Automate web server installation and configuration using EC2 User Data.
- Monitor instance health and review performance metrics through CloudWatch.
- Configure security group rules to allow HTTP traffic over port 80.
- Verify web server functionality by accessing the hosted webpage through a browser.
- Modify EC2 compute capacity and attached EBS storage.
- Test termination protection and safely terminate the EC2 instance.
## Implementation and Configuration

### 1. EC2 Instance Deployment

- Accessed the AWS Management Console and navigated to Amazon EC2.
- Launched an EC2 instance using Amazon Linux 2023.
- Selected the t3.micro instance type.
- Configured the Lab VPC and created a dedicated security group.
- Enabled termination protection.
- Configured an 8 GiB EBS volume.
- Used EC2 User Data to automate Apache installation and web server setup.

### 2. Instance Monitoring

- Verified EC2 instance status checks.
- Reviewed CloudWatch monitoring metrics.
- Retrieved the instance console screenshot to inspect system output.

### 3. Web Server and Network Configuration

- Updated the EC2 security group to allow inbound HTTP traffic on port 80.
- Accessed the instance using its public IPv4 address.
- Verified successful deployment by viewing the hosted webpage displaying "Hello From Your Web Server!"

### 4. Resource Management

- Stopped the EC2 instance before modifying its configuration.
- Changed the instance type from t3.micro to t3.small.
- Increased the attached EBS volume from 8 GiB to 10 GiB.
- Restarted the instance to apply the configuration changes.

### 5. Instance Protection and Termination

- Attempted to terminate the instance while termination protection was enabled.
- Verified that AWS prevented the termination.
- Disabled termination protection.
- Successfully terminated the EC2 instance.
## Troubleshooting and Problem Resolution

### Issue: Web Server Access Failure

During testing, selecting the AWS EC2 console's "Open address" link did not successfully load the hosted webpage.

### Investigation

- Confirmed that the EC2 instance was running.
- Reviewed instance status checks.
- Verified that the security group allowed inbound HTTP traffic on port 80.
- Tested accessing the instance directly through its public IPv4 address.

### Resolution

I discovered that manually entering the public IPv4 address with the `http://` protocol successfully loaded the webpage.

The lab configuration allowed HTTP traffic over port 80 but did not configure HTTPS access over port 443.

### Outcome

Successfully accessed the Apache-hosted webpage displaying "Hello From Your Web Server!"

### Skills Demonstrated

- Independent troubleshooting
- Logical problem-solving
- Network configuration and connectivity testing
- Understanding of HTTP and HTTPS protocols
- System verification and validation
## Project Results

Successfully completed the deployment and management of an Amazon EC2 web server.

Key outcomes included:

- Deployed a virtual server using Amazon EC2 and Amazon Linux 2023.
- Automated Apache installation and web server configuration using User Data.
- Successfully hosted and accessed a webpage through a public IPv4 address.
- Configured network access using AWS security group rules.
- Reviewed instance health and monitoring metrics.
- Modified compute and storage resources.
- Verified termination protection and completed the instance lifecycle by terminating the EC2 resource.

This project provided practical experience with cloud infrastructure, Linux-based server configuration, network security, monitoring, resource management, and troubleshooting.
## Screenshots

The following screenshots provide visual evidence of the EC2 deployment, configuration, monitoring, and testing process.

### 1. EC2 Instance Deployment
![EC2 Deployment ](Screenshots/EC2Deployment.png)

### 2. Instance Health Checks
![ Instance Details IP ](Screenshots/InstanceDetails_IP.png)

### 3. CloudWatch Monitoring
![ Monitoring Action](Screenshots/MonitoringAction.png)

### 4. Security Group Configuration
![ Security Group Modified ](Screenshots/SecurityGroupModified.png)

### 5. Web Server Testing
![ Web Server ](Screenshots/WebServer.png)

### 6. Termination Protection
![Failed Termination](Screenshots/FailedTermination.png)
![Troubleshoot Failure term](Screenshots/TroubleshootFailure_term.png)
![ Solutionterminate](Screenshots/Solution_terminate.png)
![ Term instance State](Screenshots/Term_instanceState.png)

### Troubleshooting and Problem Resolution

**Issue:** The EC2 instance's "Open address" link did not successfully load the hosted webpage.

![Web Page Error ](Screenshots/WebpageError.png)
**Investigation:** I verified that the EC2 instance was running, reviewed its status checks, and confirmed that the security group included an inbound HTTP rule allowing traffic on port 80.

**Resolution:** I investigated the connection issue and discovered that manually accessing the instance's public IPv4 address using `http://` successfully loaded the webpage, while the AWS "Open address" link did not. The lab configured HTTP access on port 80 but did not configure HTTPS on port 443.

![Troubleshoot Error](Screenshots/TroubleshootError.png)
**Outcome:** Successfully accessed the hosted webpage displaying "Hello From Your Web Server!"

![Web Server ](Screenshots/WebServer.png)
**Skills Demonstrated:**
- Independent troubleshooting
- Logical problem-solving
- Network and security group configuration
- Understanding of HTTP versus HTTPS
- Verification and validation of system functionality
