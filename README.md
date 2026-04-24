# CS 305 Module Eight Journal

## Student
Angel I. Rivera Perez

## Course
CS 305 Software Security

## Repository Purpose
This repository contains my CS 305 portfolio artifact and my Module Eight journal reflection.

## Included Artifact
Artemis Financial Practices for Secure Software Report

## Reflection

### Briefly summarize your client, Artemis Financial, and its software requirements.
Artemis Financial is a financial services company that need its software application reviewed and improved for security. The main issue was strengthening the security of the application so that the client data could be better protected during transmission and verification. The project focused on secure communication, data integrity, and identifying software vulnerabilities through testing and refactoring.

### What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What values does software security add to a company's overall well-being?
I did well identifying security weaknesses in the software and applying secure coding practices to improve the application. I reviewed the project carefully, implemented HTTPS for secure communication, used SHA-256 for checksum verification, and applied testing tools to review dependency risks. Coding securely is important because it helps protect confidentiality, integrity, and availability of information. Software security adds value to a company by reducing risk, improving trust, protecting sensitive client data, and supporting long-term business stability.

### Which part of the vulnerability assessment was challenging or helpful to you?
The most helpful part of the vulnerability assessment was learning how to connect identified vulnerabilties with real mitigation steps. It was useful to see hhow security issues in code and dependencies can affect an application in practicce. A challenging part was understanding how to interpret vulnerability scan results and determine which risks required the most attention.

### How did you increase layers of security? In the future what would you use to assess vulnerabilities and decide which mitigation techniques to use?
I increased layers of security by implementing HTTPS with TLS for encrypted communication and SHA-256 for data integrity verification. I also used certificate-based configuration and reviewed third-party dependencies with OWASP Dependency-Check. In the future, I would continue using code review, static analysis, dependency scanning, and secure coding standards to assess vulnerabilities and choose appropriate mitigation techniques.

### How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?
I made certain the application was functional and secure by running the refactored Spring Boot application, verifying that it started correctly on HTTPS port 8443, and testing the hash endpoint in the browser. I confirmed that it returned the expected JSON response with the checksum value. After refactoring, I used the OWASP Dependency-Check as a secindary static security test to review the application's dependencies and check for known vulnerabilities.

### What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?
The main resources and tools I used were Java keytool, Spring Boot configuration, encrypted communication, validation through testing, and reviewing dependency risks. These tools and practices will be useful in future secure software development tasks.

### Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?
From this assignment, I could show future employers that I can review software for security concerns, refactor an applcation to improve secure communication and data integrity, and document the process professionally. This work demonstrates practical experience with secure software practices, testing tools, and vulnerability awareness in a Java-based application.







