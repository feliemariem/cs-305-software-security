# CS-305-Software-Security

## **Artifact: Artemis Financial Practices for Secure Software Report**

📄 [View Secure Software Practices Report - Artemis Financial (PDF)](Artemis_Financial_Practices_for_Secure_Software_Report.pdf)

This repository contains my final submission for CS-305: Software Security. The artifact is a completed Practices for Secure Software Report developed for a simulated client, Artemis Financial. This project focused on identifying software vulnerabilities, refactoring code for improved security, and applying encryption and hashing algorithms to protect client data. The report demonstrates my ability to design, implement, and document secure communication protocols while aligning with industry best practices for software development and risk mitigation.

My work began with identifying vulnerabilities and developing an organized process to address them, analyzing application dependencies, documenting risks, and setting priorities for mitigation. This structure helped me stay focused on the most critical issues. For a financial services firm, maintaining strong security practices such as encryption, hashing, and HTTPS is essential for protecting client trust, minimizing loss, and ensuring business stability.

The most challenging and rewarding part of the project was analyzing vulnerability reports from OWASP Dependency-Check. The tool generated long lists of potential issues, but each required careful review to determine whether it was accurate or a false positive. Evaluating each library’s actual usage deepened my understanding of how automated tools should be used alongside human judgment. That balance between automation and critical analysis is key in real-world software security.

To strengthen system defenses, I implemented AES-GCM encryption for confidentiality, SHA-256 hashing for integrity, and HTTPS secured by a self-signed SSL certificate for data transmission. I also added Spring Security with BCrypt password encryption and developed a custom error controller to prevent exposure of sensitive information. Together, these layers created multiple lines of defense designed to reduce attack surfaces.

After refactoring, I continued dependency scans, functional tests, and HTTPS validations to confirm system stability and security. Each update was followed by additional checks to ensure no new vulnerabilities were introduced. This feedback cycle kept the project evolving through each test and improvement.

Several tools were especially effective in supporting secure development:

- Java’s MessageDigest class for generating hashes

- Java Keytool for managing SSL certificates

- OWASP Dependency-Check Maven plugin for ongoing vulnerability monitoring

These tools helped transform security concepts into practical, repeatable actions I can apply to future work.

This project represents a hands-on application of secure coding principles that is thoughtful, structured, and results-driven. It demonstrates the ability to identify and mitigate risk, implement robust solutions, and communicate outcomes clearly. For future employers, it reflects not only technical skill but also the mindset and consistency needed to build reliable, production-grade software.
