# i2i Academy Spring Boot Web Application - Homework 5

This repository contains the backend source code for the 5th homework of i2i Academy. The project focuses on creating a standalone web application using Spring Boot, deploying it locally, and publishing it live on a cloud server.

## Tools & Technologies Used
- **Programming Language:** Java 21 (OpenJDK)
- **Framework:** Spring Boot 4.1.0 (with Spring Web Starter)
- **Project Management:** Maven Wrapper (./mvnw)
- **Version Control:** Git & GitHub
- **Cloud Provider:** Amazon Web Services (AWS) EC2
- **Operating System:** Linux Ubuntu Server (LTS) on Cloud, Windows on Local

## Implementation Steps
1. Created a clean Spring Boot template using Spring Initializr with Maven and Java 21.
2. Implemented a REST Controller (`HelloController.java`) to serve the endpoint "/" and return the "Welcome to i2i Academy" text.
3. Successfully ran and validated the application on the local environment at `http://localhost:8080`.
4. Pushed the repository to GitHub using Git commands.
5. Connected to the AWS EC2 Linux instance via SSH using the `i2i-Key.pem` cryptographic key.
6. Installed OpenJDK 21 on the cloud VM, cloned the repository, and started the application live.

## Challenges Faced & Troubleshooting (Solutions)

During the development process, I encountered a few common engineering problems and resolved them successfully:

### 1. Application Compilation Errors
- **Problem:** When trying to run the Java code initially, the compiler gave a "package does not exist" error because it was triggered from a deep internal subdirectory instead of the root directory.
- **Solution:** I navigated back to the project root directory where `pom.xml` is located and used `./mvnw spring-boot:run` to let Maven download dependencies properly.

### 2. Git Installation and Path Configuration
- **Problem:** The terminal did not recognize the `git` command when trying to initialize the local repo.
- **Solution:** I installed Git for Windows, restarted VS Code, and successfully initialized the Git environment.

### 3. GitHub Authentication Policy
- **Problem:** The standard password login was rejected by GitHub during the push operation due to their security policies.
- **Solution:** I generated a Personal Access Token (classic) with repository permissions from GitHub Developer Settings and used it as the password to successfully authenticate.

### 4. Port 8080 Conflict on Cloud Server
- **Problem:** When trying to deploy the application on AWS EC2, Spring Boot failed to start because port 8080 was already occupied by a running Docker container from a previous homework project.
- **Solution:** I ran `sudo docker ps` to identify the old active container, stopped it using `sudo docker stop <container-id>`, cleared the port completely, and then ran the Spring Boot server smoothly.

---
*Developed by Emir - i2i Academy 2026*