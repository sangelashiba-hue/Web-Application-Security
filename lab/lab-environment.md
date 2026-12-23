# Web Application Security – Lab Environment

## 1. Objective
To establish a controlled environment for learning and testing web application security vulnerabilities.

## 2. Lab Tools

| Tool | Purpose |
|---|---|
| OWASP Juice Shop | Vulnerable practice application |
| Docker | Local application deployment |
| Burp Suite Community | HTTP request and response analysis |
| Google Chrome | Application testing |
| GitHub | Project documentation |

## 3. Lab Environment Configuration

**Practice Application:** OWASP Juice Shop

**Deployment Method:** Docker (Local Environment)

**Local URL:** http://localhost:3000

## 4. Setup Procedure

1. Install Docker Desktop.
2. Open the terminal.
3. Run the following command:

```bash
docker run -d -p 3000:3000 bkimminich/juice-shop
```

4. Open Google Chrome.
5. Navigate to http://localhost:3000.
6. Verify that the OWASP Juice Shop application loads successfully.

## 5. Security Testing Scope

- HTTP request and response analysis.
- Authentication and session management.
- Input validation.
- Access control testing.
- Identification of common web vulnerabilities.

## 6. Safety Guidelines

- Perform testing only in the local practice environment.
- Do not test unauthorized websites.
- Do not access real user data.
- Document all findings and remediation steps.

## 7. Expected Outcome

A controlled security testing environment ready for vulnerability identification, analysis and remediation.
## Practical Lab Setup

- **Application:** OWASP Juice Shop
- **Environment:** Docker Desktop
- **Platform:** Windows
- **Local URL:** http://localhost:3000
- **Container Name:** juice-shop
- **Port:** 3000
- **Status:** Successfully Running

## Initial Reconnaissance

The OWASP Juice Shop application was deployed locally using Docker for authorized security testing.

The application interface and security challenge categories were explored.
