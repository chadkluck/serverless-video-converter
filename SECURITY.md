# Security Policy

This repository is built with security best practices in mind. 

It demonstrates and encourages:
- Failing deployments when dependency vulnerability checks fail
- Implementing role-based access with the Principle of Least Privilege
- Standardizing tagging and naming conventions to better scope access policies
- Use of SSM Parameter Store and Secrets Manager for sensitive information
- Retaining logs for a limited time and purging after expiration

It is the responsibility of the developer/maintainer of any repository that was cloned, forked, copied, or otherwise, to:
- Maintain and improve upon practices described above
- Update all external Python libraries and Node packages to secure versions
- Update Lambda layers regularly to latest versions
- Practice safe coding and scripting
- Utilize industry best practices and standards for security

## Reporting a Vulnerability

This repository was created using [63klabs Atlantis Starter #01](https://github.com/63Klabs/atlantis-starter-01-basic-apigw-lambda-py) as a template.

### Starter Code

If you find a **vulnerability in the code or configuration provided by the starter**, please to report it using the [Atlantis Starter #01 Security and quality](https://github.com/63Klabs/atlantis-starter-01-basic-apigw-lambda-py/security) section of the starter GitHub repository.

### Video Converter

If you discover a **vulnerability in code specific to the video converter application** then you are encouraged to report it using the [Serverless Video Converter Security and quality](https://github.com/chadkluck/serverless-video-converter/security) section of the video converter GitHub repository.

### Third Party Custom Code

If this repository was NOT cloned from chadkluck/serverless-video-converter and the vulnerability is not present in the 63Klabs Starter 01 or chadkluck/serverless-video-converter, then report it to the repository it was cloned from.