# SWynex Cloud Computing Internship
## Task 01: Design Architecture

### 1. Project Overview
This project demonstrates a simulated cloud architecture focusing on identity, storage and network security boundaries.

The practical implementation uses Ubuntu (WSL) and Docker Desktop as a local sandbox.

### 2. Technologies Used
- Ubuntu Linux
- Windows Subsystem for Linux (WSL)
- Docker Desktop
- Docker Bridge Network
- Nginx Web Server
- Linux File Permissions

### 3. Security Components

#### Identity and Access Control
Linux file permissions were used to demonstrate restricted access.
The chmod 600 command restricted file access to the owner.

#### Storage Security
A private storage directory was created.
Directory permission: 700
File permission: 600

#### Network Security
A Docker internal network named swynex-isolated-network was created.
Network subnet: 172.20.0.0/16
Internal setting: true

An Nginx container was deployed and successfully accessed by another container on the same network.

### 4. Validation Results

| Test | Description | Result |
|------|-------------|--------|
| Test 1 | Identity and access permissions | PASS |
| Test 2 | Private storage permissions | PASS |
| Test 3 | Internal network communication | PASS |

### 5. Evidence
The evidence folder contains validation reports, network configuration and screenshots.

### 6. Architecture
The proposed architecture is based on AWS security concepts:
- AWS Identity and Access Management (IAM)
- Amazon Simple Storage Service (S3)
- Amazon Virtual Private Cloud (VPC)
- Amazon Elastic Compute Cloud (EC2)

### 7. Limitations
This project was implemented in a local sandbox environment.
AWS services were not deployed or tested directly.
Linux permissions simulate identity and storage access controls.
Docker networking simulates network isolation.

### 8. Conclusion
The project demonstrates fundamental cloud security concepts through practical local testing. All three validation areas produced the expected results.
