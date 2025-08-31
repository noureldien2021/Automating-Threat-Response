## Automating Threat Response

## Table of Content
- [Solution Overview](#solution-overview)
- [Architecture Diagram](#architecture-diagram)
- [WorkFlow](#WorkFlow)
- [Contact / Support](#contact--support)

 




# Solution Overview

**Description**
security automation task using AWS services to detect and respond to threats in real time. 

**AWS Services Used**

1. Amazon GuardDuty – Monitors and detects suspicious activity in real time.
2. AWS EventBridge – Captures GuardDuty findings and triggers automated responses.
3. AWS Lambda – Executes actions automatically, stopping a compromised EC2 instance.
4. AWS SNS – Sends email notifications to alert users of detected threats and system changes.



# Architecture Diagram

![Architecture Diagram](https://github.com/noureldien2021/Automating-Threat-Response/blob/main/Automating-Threat-Response.jpg)


# WorkFlow
1. Two EC2 instances: One designated as trusted, and the other as a threat.
2. GuardDuty detects any suspicious connection attempts.
3. EventBridge captures the GuardDuty finding and triggers an automated response.
4. Lambda function is executed to stop the trusted EC2 instance as a protective measure.
5. SNS sends an email notification to inform users about the detected threat and automated action taken.


This security automation workflow ensures a fast and efficient response to potential threats, reducing risks and strengthening cloud security.



# Contact / Support

For any questions or support regarding this project, you can reach me at:

- **Email:** noureldiensami2021@gmail.com
- **LinkedIn:** [Noureldin Sami](https://www.linkedin.com/in/noureldien-sami/)
- **Website:** [Noureldin Sami](https://noureldien-sami2024.netlify.app/)  
- **GitHub Issues:** [Open an Issue](https://github.com/noureldien2021/Project-2-Serverless-Image-Processing-with-S3-and-Lambda/issues)
 
