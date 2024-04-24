# Operational Documentation

This document outlines the operational security practices adopted by our team to ensure the integrity and confidentiality of the data managed by the User Service. Our commitment to security involves a comprehensive approach, addressing potential vulnerabilities and protecting our user's information.

## Security Practices

### Sensitive Data Handling
* **Passwords:** We store passwords in MariaDB and hash them with [Symfony Security Bundle](https://symfony.com/doc/current/security.html#registering-the-user-hashing-passwords). You can find our config for it [here](https://github.com/VilnaCRM-Org/user-service/blob/main/config/packages/security.yaml). 
* **Confirmation Tokens:** Confirmation Tokens are used to confirm the user's email. In User Service, they are represented by hexadecimal strings, and stored in Redis for a limited time. You can find our config for it [here](https://github.com/VilnaCRM-Org/user-service/blob/main/config/packages/cache.yaml). 


### GitHub CI Security Checks

Our CI pipeline incorporates several security checks to ensure the ongoing security of the application:
* **Symfony Security Check:** The Symfony security check is part of our CI pipeline, ensuring that our Symfony application does not have known vulnerabilities. This check is performed by the Symfony CLI tool, which scans the project's dependencies against the Symfony security advisories database. You can check the last execution result [here](https://github.com/VilnaCRM-Org/user-service/actions/workflows/symfony.yml?query=branch%3Amain). 
* **Dependabot:** [Dependabot](https://github.com/dependabot) is a vital tool integrated into our GitHub repository to monitor the dependencies defined in `composer.json`, 'Dockerfile', and other configuration files for known vulnerabilities. When Dependabot detects a vulnerable dependency, it automatically opens a pull request to update the dependency to a secure version, and we fix it ASAP.
* **Snyk:** [Snyk](https://snyk.io/) is a leading security platform that helps ensure code security by identifying and fixing vulnerabilities in open-source dependencies and container images. It provides real-time scanning and alerts for vulnerabilities, allowing developers to address issues promptly to maintain the security of their applications. By integrating Snyk into CI/CD pipelines, teams can automate vulnerability checks and prioritize fixing warnings as soon as they arise, thereby minimizing the risk of security breaches.

Learn more about [[Security Documentation|Security-Documentation]]