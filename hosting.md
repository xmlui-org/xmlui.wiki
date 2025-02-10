# **Deploying an XMLUI helper service on AWS EC2**
This guide helps you deploy your **SQLite-backed service** on **AWS EC2**.  

Depending on your experience level and permissions, there are **four deployment paths**:  
- **Using SSH vs. No SSH**  
- **Provisioning the EC2 instance yourself vs. Admin-provisioned**  

Follow the **path that best matches your access level**.

---

## **📌 Table of Contents**
1. [Dev Uses SSH & Provisions EC2](#dev-uses-ssh--provisions-ec2)
2. [Dev Uses SSH & Admin Provisions EC2](#dev-uses-ssh--admin-provisions-ec2)
3. [Dev Uses No SSH & Provisions EC2](#dev-uses-no-ssh--provisions-ec2)
4. [Dev Uses No SSH & Admin Provisions EC2](#dev-uses-no-ssh--admin-provisions-ec2)

---

## **🔀 Deployment Paths**

### **🔹 Dev Uses SSH & Provisions EC2**
<details>
  <summary><strong>Click to Expand</strong></summary>

### **Overview**
- You will **create the EC2 instance** and **set up SSH access**.
- You will **manually upload and run** the SQLite server.

### **Steps**
1. **Log into AWS** and go to **EC2 Dashboard**.
2. **Launch a new EC2 instance**:
   - Choose **Amazon Linux 2** or **Ubuntu 22.04**.
   - Select instance type **t3.micro** (or similar).
   - Create a **Security Group** allowing:
     - `SSH (22)` (Your IP only)
     - `TCP (8081)` (Open to the web for API access).
   - **Create a key pair** and **download the `.pem` file**.
   - Click **Launch**.

3. **Connect to EC2 using SSH**:
   ```sh
   ssh -i my-key.pem ec2-user@YOUR_EC2_PUBLIC_IP
</details>


```mermaid
graph TD;
    A[Business Developer] -->|Uses SSH| B[Dev creates EC2 & uses SSH];
    A -->|No SSH| C[Dev uses AWS Console];

    B -->|Admin provisions EC2| D[Admin sets up EC2, Dev connects via SSH];
    B -->|Dev provisions EC2| E[Dev sets up EC2 & Security Group];

    C -->|Admin provisions EC2| F[Admin sets up EC2, Dev uses S3 + Session Manager];
    C -->|Dev provisions EC2| G[Dev sets up EC2 & uses S3 + Session Manager];

    D -->|Deploy SQLite Server| X1[SSH: Upload files & start server];
    E -->|Deploy SQLite Server| X2[SSH: Upload files & start server];

    F -->|Deploy SQLite Server| X3[S3 Upload & EC2 Session Manager];
    G -->|Deploy SQLite Server| X4[S3 Upload & EC2 Session Manager];

    style A fill:#f9f,stroke:#333,stroke-width:2px;
    style B fill:#bbf,stroke:#333,stroke-width:2px;
    style C fill:#bbf,stroke:#333,stroke-width:2px;
    style D fill:#bfb,stroke:#333,stroke-width:2px;
    style E fill:#bfb,stroke:#333,stroke-width:2px;
    style F fill:#ffb,stroke:#333,stroke-width:2px;
    style G fill:#ffb,stroke:#333,stroke-width:2px;
```
