# **Deploying an XMLUI helper service on AWS EC2**

This guide helps you deploy a basic **XMLUI helper service** on **AWS EC2**.

## What is helper service and why do I need it?
You might not need it! A basic XMLUI app can run from an S3 bucket with no extra support, see the [guiden for basic S3 hosting](guide-basic-s3-bucket-hosting) with no extra support. You'll need a helper service for one or both of these reasons:

- Your app uses SQL to read from and/or write to a database.

- Your app needs to read from and/or write to an API that does not support CORS.

We provide a [lightweight open source server]() that enables both. It's a single binary that you can easily copy into any deployment. It embeds SQLite, and defaults to a file, `data.db`, that you can also easily deploy. You can go a long way with SQLite! But if you want to use your own database, the server's `/query` endpoint can be adjusted to point to it.

Similarly the CORS proxy (the `/proxy`) endpoint can be adjusted to point to your own service if desired.

Depending on your experience level and permissions, there are four deployment paths, follow the one that best matches your access level.

---

## **📌 Table of Contents**
- I am allowed to use a CloudFormation template to provision the instance.
- My admin can use a CloudFormation template on my behalf to provision the instance.
- I want to use the AWS console, and am allowed to provision an EC2 instance.
- I want to use the AWS console, but my admin has to provision the instance.
- I am OK with SSH and allowed to provision the instance.
- I am OK with SSH but my admin has to provision the instance.


---

## **🔀 Deployment Paths**

### **🔹 Dev Uses SSH & Provisions EC2**
<details>
  <summary><strong>Details</strong></summary>

### **Overview**
- You will **create the EC2 instance** and **set up SSH access**.
- You will **manually upload and run** the server.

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
    A[Business Developer] -->|Allowed to use CloudFormation| B[Dev provisions EC2 via CloudFormation];
    A -->|Admin provisions CloudFormation| C[Admin provisions EC2 via CloudFormation];

    A -->|Wants to use AWS Console| D[Dev provisions EC2 via AWS Console];
    A -->|Admin provisions EC2| E[Admin provisions EC2, Dev uses AWS Console];

    A -->|Uses SSH| F[Dev provisions EC2 & connects via SSH];
    A -->|Admin provisions EC2| G[Admin provisions EC2, Dev connects via SSH];

    B -->|Deploy Server| X1[CloudFormation + S3 Upload + Session Manager];
    C -->|Deploy Server| X2[CloudFormation + S3 Upload + Session Manager];

    D -->|Deploy Server| X3[AWS Console + S3 Upload + Session Manager];
    E -->|Deploy Server| X4[AWS Console + S3 Upload + Session Manager];

    F -->|Deploy Server| X5[SSH: Upload files & start server];
    G -->|Deploy Server| X6[SSH: Upload files & start server];

    style A fill:#f9f,stroke:#333,stroke-width:2px;
    style B fill:#bbf,stroke:#333,stroke-width:2px;
    style C fill:#bbf,stroke:#333,stroke-width:2px;
    style D fill:#ffb,stroke:#333,stroke-width:2px;
    style E fill:#ffb,stroke:#333,stroke-width:2px;
    style F fill:#bfb,stroke:#333,stroke-width:2px;
    style G fill:#bfb,stroke:#333,stroke-width:2px;
```


