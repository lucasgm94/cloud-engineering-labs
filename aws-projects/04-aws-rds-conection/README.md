# 🗄️ Lab 04: AWS RDS (MySQL) Connection & Query Practice

## 🎯 Objective
Document the setup and connectivity workflow between a local SQL client and a managed **Amazon RDS (MySQL)** instance, along with practical SQL exercises executed against the cloud database.

## 🛠️ Tech Stack & Tools
- **Cloud Database:** AWS RDS (MySQL)
- **Client / IDE:** MySQL Workbench / SQL client
- **Language:** SQL

## 📂 Project Structure
- `connection-aws-exercise.sql`: SQL script with connection verification and practice queries.
- `screenshots/`: Visual evidence of the AWS RDS instance setup, connection configuration, and query execution.
- `README.md`: Lab documentation and notes.

## ⚙️ Operational & FinOps Notes
- **Security & Access:** Database access is configured for controlled testing; avoid exposing instances publicly with open CIDR (`0.0.0.0/0`) rules in real or long-lived environments.
- **Cost Control (FinOps):** Always stop or delete RDS instances after completing practice sessions to avoid ongoing compute and storage charges.

## 🧾 Disclaimer
This lab is created for educational, training, and portfolio demonstration purposes using controlled test environments.

---
👋 **Author:** Lucas Martinez (`lucasgm94`)  
🔗 **GitHub Profile:** [https://github.com/lucasgm94](https://github.com/lucasgm94)