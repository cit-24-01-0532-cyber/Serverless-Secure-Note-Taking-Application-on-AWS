# AWS Serverless Full-Stack Solution: Secure Notes & Automated Image Pipeline

A robust, cloud-native application built on **Amazon Web Services (AWS)** that demonstrates serverless architecture, secure user authentication, and event-driven backend automation.

---

## 🚀 Overview

This project consists of two primary cloud-native components:
1. **Secure Notes Application:** A web app hosted on S3 that uses Amazon Cognito for user identity management and API Gateway/Lambda for secure data handling.
2. **Automated Image Processing:** An event-driven pipeline where uploading an image to a source S3 bucket automatically triggers a Lambda function to process/copy the file to a destination bucket.

## 🛠️ Architecture



- **Frontend:** Amazon S3 (Static Website Hosting)
- **Security:** Amazon Cognito (User Pools, OAuth 2.0, Implicit Grant)
- **API Management:** AWS API Gateway
- **Compute:** AWS Lambda (Python with Boto3)
- **Storage:** Amazon S3 (Source & Destination Buckets)

---

## ✨ Key Features

### 1. Secure Authentication (OIDC/OAuth 2.0)
- User sign-up and sign-in managed via **Amazon Cognito**.
- Secure communication using **ID Tokens** passed via Authorization headers.
- Protected API endpoints that only allow requests from authenticated users.

### 2. Event-Driven Image Pipeline
- Automated workflow using **S3 Event Notifications**.
- Real-time processing using **Lambda** whenever a new file is uploaded.
- Seamless bucket-to-bucket data transfer using the AWS SDK for Python (**Boto3**).

### 3. Serverless Scalability
- Zero servers to manage. 
- Automatically scales based on user traffic and processing load.
- Cost-effective "Pay-as-you-go" model.

---

## 📂 Project Structure

- `/frontend`: Contains the `index.html` file (JavaScript/Fetch API).
- `/lambda`: Python scripts for the Image Resizer/Processor function.
- `/screenshots`: Visual evidence of the AWS Console configuration.

---

## 🔧 How to Use

1. **Deploy Frontend:** Upload the `index.html` to an S3 bucket configured for static hosting.
2. **Configure Cognito:** Set up a User Pool and App Client. Add the S3 Object URL to the "Allowed Callback URLs".
3. **Lambda Setup:** Create a Lambda function with the provided Python code and set an S3 trigger for your source bucket.
4. **Test:** Log in via the Cognito-managed UI, save a note, and try uploading an image to the source bucket to see the automation in action!

---

## 📸 Screenshots
(file:///C:/Users/M%20S%20I/Pictures/project/Screenshot%202026-05-03%20091829.png)
(file:///C:/Users/M%20S%20I/Pictures/project/Screenshot%202026-05-03%20091839.png)
(file:///C:/Users/M%20S%20I/Pictures/project/Screenshot%202026-05-03%20091948.png)


---

**Developed by Isara 🚀** Exploring the power of Cloud Infrastructure!
