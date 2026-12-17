# SWynex Cloud Computing Internship
cd "/mnt/d/SWYNEX Internship/SWynex-Task01"
nano README.md## Task 01: Design Architecture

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

# SWynex Cloud Computing Internship

## Task 01: Design Architecture

### 1. Project Overview

This project is part of the SWynex Cloud Computing Internship. The objective of Task 01 is to design a simulated cloud architecture that demonstrates three important security boundaries:

- Identity and Access Control
- Storage Security
- Network Security

The project includes a proposed cloud architecture, practical validation using a local sandbox environment, and supporting evidence.

The architecture is based on Amazon Web Services (AWS) concepts. Practical testing was performed using Ubuntu Linux, Windows Subsystem for Linux (WSL), and Docker Desktop. No actual AWS resources or production systems were used.

---

### 2. Task Objectives

The main objectives of this assignment are:

1. Design a logical cloud architecture showing identity, storage, and network boundaries.
2. Review and use the supplied `practice-data.csv` file.
3. Demonstrate access control using Linux file permissions.
4. Demonstrate private storage permissions.
5. Demonstrate network isolation using Docker.
6. Perform at least three validation tests and record expected and observed results.
7. Document the setup, assumptions, evidence, and limitations.

---

### 3. Input Dataset

The supplied file `practice-data.csv` was used as the original project input.

The dataset contains 24 records and five columns:

| Column      | Description                 |
| ----------- | --------------------------- |
| component   | Cloud component category    |
| environment | Environment category        |
| requests    | Number of requests          |
| storage_gb  | Storage amount in gigabytes |
| unit_cost   | Supplied unit cost value    |

The dataset includes Compute, Storage, and Network components across Local and Preview environments.

The dataset was used as practice input for understanding the project components and preparing the architecture.

**Note:** The currency and billing period for `unit_cost` are not specified in the supplied dataset. Therefore, no confirmed cloud billing calculation was performed.

---

### 4. Proposed Cloud Architecture

The proposed architecture uses AWS services to demonstrate a secure cloud deployment design.

#### 4.1 Identity and Access Control

**Service:** AWS Identity and Access Management (IAM)

- Controls access to cloud resources.
- Uses users, roles, and policies.
- Applies the principle of least privilege.
- Restricts access according to responsibilities.

#### 4.2 Storage Security

**Service:** Amazon Simple Storage Service (Amazon S3)

- Stores application files and project data.
- Uses a private storage bucket.
- Blocks unnecessary public access.
- Allows access through authorized identities and policies.

#### 4.3 Network Security

**Service:** Amazon Virtual Private Cloud (Amazon VPC)

- Provides an isolated cloud network.
- Separates public and private network areas.
- Restricts communication between resources.
- Uses security rules to control permitted traffic.

#### 4.4 Application Computing

**Service:** Amazon Elastic Compute Cloud (Amazon EC2)

- Provides computing resources for the application.
- Hosts application components in private network areas.
- Allows controlled communication with other resources.

#### 4.5 Architecture Diagram

The proposed architecture diagram is available in:

`architecture-diagram.jpeg`

The diagram represents the logical design. It is not a screenshot of a deployed AWS environment.

---

### 5. Technologies and Tools Used

| Technology                        | Purpose                        |
| --------------------------------- | ------------------------------ |
| Ubuntu Linux                      | Local testing environment      |
| Windows Subsystem for Linux (WSL) | Runs Ubuntu on Windows         |
| Docker Desktop                    | Container management           |
| Docker Bridge Network             | Container networking           |
| Nginx                             | Web server for network testing |
| Linux File Permissions            | Access control demonstration   |
| Git                               | Version control                |
| GitHub                            | Project repository             |
| AWS Architecture Services         | Proposed cloud architecture    |

---

### 6. Practical Implementation

All practical tests were performed in a local sandbox environment.

#### Test 1: Identity and Access Control

**Objective:** Demonstrate restricted file access using Linux permissions.

A confidential practice file was created in Ubuntu. The following command was used:

```bash
chmod 600 confidential.txt
```

**Expected Result:**

Only the file owner should have read and write permissions.

**Observed Result:**

```text
-rw-------
```

**Validation Result:** PASS

**Evidence:**

- `evidence/identity-validation.txt`
- `evidence/identity-validation.png`

#### Test 2: Storage Security

**Objective:** Demonstrate restricted access to a private storage directory and its file.

The following permissions were applied:

```bash
chmod 700 private-storage
chmod 600 private-storage/project-data.txt
```

**Expected Result:**

- Directory permission should be `700`.
- File permission should be `600`.

**Observed Result:**

Directory:

```text
drwx------
```

File:

```text
-rw-------
```

**Validation Result:** PASS

**Evidence:**

- `evidence/storage-validation.txt`
- `evidence/storage-validation.png`

#### Test 3: Network Security

**Objective:** Demonstrate network isolation and communication between containers.

An internal Docker network was created:

```bash
docker network create --internal swynex-isolated-network
```

An Nginx container was deployed inside the network:

```bash
docker run -d --name swynex-isolated-web --network swynex-isolated-network nginx:alpine
```

The network configuration was inspected:

```bash
docker network inspect swynex-isolated-network
```

**Expected Result:**

- The Docker network should be created successfully.
- The internal setting should be `true`.
- Containers connected to the network should communicate.
- No host port should be published for the Nginx container.

**Observed Result:**

- Internal network created successfully.
- Internal setting confirmed as `true`.
- Nginx welcome page received through an internal container request.
- No host port was published.

**Validation Result:** PASS

**Evidence:**

- `evidence/network-validation.txt`
- `evidence/network-validation.png`
- `evidence/network-inspection.json`
- `evidence/network-response.html`

---

### 7. Validation Summary

| Test   | Security Area | Expected Result                              | Observed Result                              | Status |
| ------ | ------------- | -------------------------------------------- | -------------------------------------------- | ------ |
| Test 1 | Identity      | Restricted file permissions                  | Permission `600` applied                     | PASS   |
| Test 2 | Storage       | Restricted directory and file access         | Directory `700`, file `600`                  | PASS   |
| Test 3 | Network       | Internal network isolation and communication | Internal network and Nginx response verified | PASS   |

**Overall Result:** All three local sandbox validation tests passed.

---

### 8. Project Directory Structure

```text
SWynex-Task01/
│
├── README.md
├── practice-data.csv
├── architecture-diagram.jpeg
│
├── evidence/
│   ├── identity-validation.txt
│   ├── identity-validation.png
│   ├── storage-validation.txt
│   ├── storage-validation.png
│   ├── network-validation.txt
│   ├── network-validation.png
│   ├── network-inspection.json
│   └── network-response.html
│
├── identity-test/
│   └── confidential.txt
│
├── storage-test/
│   └── private-storage/
│       └── project-data.txt
│
└── network-test/
```

---

### 9. Security Considerations

The following security principles were considered during the project:

- Apply least-privilege access.
- Restrict unauthorized access to confidential files.
- Keep storage private by default.
- Isolate network resources.
- Allow only required communication between components.
- Avoid storing passwords, access tokens, or other credentials in project files.
- Use synthetic practice data and local sandbox environments.

---

### 10. Assumptions and Limitations

1. AWS was selected as the reference cloud provider for the proposed architecture.
2. The architecture represents a simulated demonstration web application.
3. No AWS account or actual AWS services were used.
4. Linux file permissions were used to demonstrate basic access-control concepts.
5. Docker networking was used to demonstrate local network isolation.
6. The practical implementation is not equivalent to a complete AWS deployment.
7. No production data, credentials, or real customer information were used.
8. Cloud billing and performance were not tested.

---

### 11. Conclusion

This assignment demonstrates the design of a simulated cloud architecture with identity, storage, and network security boundaries.

The proposed architecture uses AWS security concepts, while practical validation was performed using Ubuntu Linux and Docker Desktop in a local sandbox environment.

All three validation tests produced the expected results. Supporting screenshots, validation reports, network configuration, and response evidence are included in the project directory.

The project provides a practical demonstration of fundamental cloud computing and security concepts while documenting the assumptions and limitations of the implementation.

---



