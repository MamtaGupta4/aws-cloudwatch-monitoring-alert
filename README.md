# 📊 AWS CloudWatch Monitoring & SNS Email Alerts

![AWS](https://img.shields.io/badge/AWS-CloudWatch-orange?logo=amazonaws)
![CloudWatch](https://img.shields.io/badge/Service-CloudWatch-blue)
![Amazon SNS](https://img.shields.io/badge/Service-Amazon%20SNS-yellow)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

---

# 📌 Project Overview

This project demonstrates how to monitor an Amazon EC2 instance using Amazon CloudWatch and receive email notifications using Amazon SNS when CPU utilization exceeds a defined threshold.

A CloudWatch Alarm was created to monitor the CPU utilization of an EC2 instance. When the CPU usage exceeded 70%, the alarm changed from **OK** to **ALARM** and an email notification was sent through Amazon SNS.

---

# 🎯 Objectives

- Monitor an EC2 instance using CloudWatch
- View CPU Utilization metrics
- Create a CloudWatch Alarm
- Configure Amazon SNS for email notifications
- Generate CPU load using the Linux `stress` command
- Trigger the alarm and receive an email notification

---

# 🏗️ Architecture

```text
             Amazon EC2 Instance
                     │
                     ▼
        CloudWatch CPUUtilization Metric
                     │
                     ▼
            CloudWatch Alarm (>70%)
                     │
                     ▼
              Amazon SNS Topic
                     │
                     ▼
           Email Notification (Gmail)
```

---

# ☁️ AWS Services Used

- Amazon EC2
- Amazon CloudWatch
- Amazon SNS

---

# 🛠️ Tools & Technologies

- Amazon Linux 2023
- Linux Terminal
- CloudWatch Metrics
- CloudWatch Alarm
- Amazon SNS
- Stress Utility

---

# 📂 Project Structure

```text
aws-cloudwatch-monitoring-alert/
│
├── README.md
└── screenshots/
    ├── 01-cloudwatch-dashboard.png
    ├── 02-cpu-metric.png
    ├── 03-create-alarm.png
    ├── 04-alarm-triggered.png
    └── 05-email-notification.png
```

---

# 🚀 Project Workflow

```text
Launch EC2 Instance
        │
        ▼
Monitor CPUUtilization
        │
        ▼
Create CloudWatch Alarm
        │
        ▼
Create SNS Topic
        │
        ▼
Subscribe Email
        │
        ▼
Generate CPU Load
        │
        ▼
Alarm Triggered
        │
        ▼
Email Notification Received
```

---

# 🚀 Implementation Steps

## Step 1

Launched an Amazon EC2 instance running Amazon Linux.

---

## Step 2

Opened Amazon CloudWatch and selected the **CPUUtilization** metric for the EC2 instance.

---

## Step 3

Created a CloudWatch Alarm with the following condition:

- Metric: CPUUtilization
- Threshold: Greater than 70%
- Evaluation Period: 5 Minutes

---

## Step 4

Created a new Amazon SNS topic.

---

## Step 5

Subscribed a Gmail address to the SNS topic and confirmed the email subscription.

---

## Step 6

Connected to the EC2 instance using SSH.

---

## Step 7

Installed the stress utility.

```bash
sudo dnf install -y stress
```

---

## Step 8

Generated CPU load.

```bash
stress --cpu 2 --timeout 300
```

---

## Step 9

Verified that the CloudWatch Alarm changed from **OK** to **ALARM** and an email notification was received.

---

# 📷 Project Screenshots

## CloudWatch Dashboard

![alt text](image.png)

---

## CPU Utilization Metric

![alt text](image-1.png)

---

## Create Alarm

![alt text](image-2.png)

![alt text](image-3.png)

![alt text](image-4.png)

![alt text](image-7.png)


---

## Alarm Triggered

![alt text](image-6.png)

---

## Email Notification

![alt text](image-5.png)

---

# 📚 What I Learned

Through this project, I learned how to:

- Monitor AWS resources using CloudWatch
- Understand CloudWatch Metrics
- Create CloudWatch Alarms
- Configure Amazon SNS
- Receive email alerts
- Generate CPU load using Linux
- Test monitoring and alerting in AWS

---

# 💼 Real-World Use Case

Organizations use Amazon CloudWatch to continuously monitor servers, applications, and AWS resources. When CPU usage, memory usage, or other metrics exceed a defined threshold, CloudWatch sends notifications through Amazon SNS so administrators can quickly respond and prevent service disruptions.

---

# 🎓 Skills Demonstrated

- Amazon EC2
- Amazon CloudWatch
- CloudWatch Metrics
- CloudWatch Alarms
- Amazon SNS
- Linux Administration
- Monitoring & Alerting
- AWS Monitoring

---

# 📖 Interview Questions

### What is Amazon CloudWatch?

Amazon CloudWatch is an AWS monitoring service used to collect metrics, monitor resources, create alarms, and send notifications.

---

### What is a CloudWatch Metric?

A metric is a measurable value that represents the performance of an AWS resource, such as CPU Utilization or Network Traffic.

---

### What is a CloudWatch Alarm?

A CloudWatch Alarm monitors a metric and changes its state when a defined threshold is reached.

---

### What is Amazon SNS?

Amazon Simple Notification Service (SNS) is used to send notifications through email, SMS, and other supported endpoints.

---

### Why did you use the stress command?

The stress command was used to increase CPU utilization so the CloudWatch Alarm could be tested.

---

### What happened when the CPU utilization exceeded 70%?

The CloudWatch Alarm changed from **OK** to **ALARM**, and an email notification was sent through Amazon SNS.

---

# 📌 Conclusion

This project provided hands-on experience with AWS monitoring and alerting. I successfully monitored an EC2 instance using Amazon CloudWatch, created a CPU utilization alarm, integrated it with Amazon SNS, generated CPU load using the Linux stress utility, and verified that email notifications were received when the alarm threshold was exceeded.

---

# 👩‍💻 Author

**Mamta Gupta**

- GitHub: https://github.com/MamtaGupta4
- LinkedIn: https://linkedin.com/in/mamtagupta2

---

## ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub.