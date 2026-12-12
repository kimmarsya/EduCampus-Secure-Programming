# EduCampus Integrated Student Portal & Grade Roster Engine

**TTTN3133 – Secure Programming \| Case Study 3 \| Group Mendonia (5)**  
Universiti Kebangsaan Malaysia (UKM), Faculty of Information Science and Technology  
Semester 1, Session 2026/2027  
Lab instructor: Ts. Dr. Nur Hanis Sabrina

## Group members

| Matric number | Name                                 | Contribution |
|---------------|--------------------------------------|--------------|
| A220969       | Hanis Nabihah binti Mohd Jaini       | 33.33%       |
| A216645       | Nur Amalia Marsya binti Mohd Effandi | 33.33%       |
| A216805       | Dyan binti Azizol                    | 33.33%       |

## Project overview

EduCampus is an academic web application supporting authentication, discussion forums, assignment uploads, grade management and grade analytics. This educational project analyses six security flaws, implements mitigations and compares application behaviour before and after mitigation. The analysis includes DFDs, trust boundaries, STRIDE, CWE, OWASP Top 10 (2021), the Seven Pernicious Kingdoms and static application security testing (SAST).

## Project versions

- **EduCampusV2:** Local educational demonstration of vulnerable behaviour.
- **EduCampusV2-Secure:** Refactored application with security controls.
- **Historical Flaw 6 evidence:** Both archives contain `lab-evidence/flaw6-before/DBConnector.java`. The active DBConnector in both archives already uses environment variables; the historical file documents the original hardcoded credential weakness.

## Requirements

- JDK 21
- Eclipse IDE for Enterprise Java and Web Developers
- Apache Tomcat 10.1.36 (Jakarta Servlet 6.0)
- Web browser
- H2 2.5.252 JDBC driver (included in `src/main/webapp/WEB-INF/lib`)
- Semgrep and WSL for optional static analysis

No separate database server is required for the embedded H2 database.

## Installation and setup

1.  Extract the selected project archive into a local folder.
2.  In Eclipse, choose **File \> Import \> General \> Existing Projects into Workspace**.
3.  Select the inner project folder containing `.project` and `.settings`, then click **Finish**.
4.  Configure JDK 21 under **Project Properties \> Java Build Path**.
5.  In the Servers view, create an Apache Tomcat v10.1 server and select the Tomcat installation directory.
6.  Under **Project Properties \> Targeted Runtimes**, select the configured Tomcat runtime.
7.  Configure the environment variables described below.
8.  Right-click the project and choose **Run As \> Run on Server**.

### Database configuration

The active DBConnector reads the following environment variables:

| Variable                | Purpose                    |
|-------------------------|----------------------------|
| `EDUCAMPUS_DB_USER`     | Local H2 database username |
| `EDUCAMPUS_DB_PASSWORD` | Local H2 database password |

In Eclipse, double-click the Tomcat server, select **Open Launch Configuration \> Environment**, add the variables with appropriate non-empty local test credentials, apply the changes and restart the server. Never commit actual secrets. Missing credentials cause the DBConnector connection to be rejected.

### Running the two versions

Both submitted archives currently declare the Eclipse project name `EduCampus` and context root `EduCampusV2`. The simplest approach is to run each version separately in its own Eclipse workspace and stop the first server before starting the second.

With the default Tomcat port, the login page is available at:

`http://localhost:8080/EduCampusV2/login`

If running both versions simultaneously, use separate local Tomcat instances with non-conflicting ports and separate workspaces. Alternatively, configure distinct project names and context roots before deployment; verify the actual URLs in Eclipse. Use separate browser sessions when comparing versions.

## Project structure

``` text
EduCampus/
├── .project
├── .settings/
├── src/main/java/com/educampus/
│   ├── LoginServlet.java
│   ├── LogoutServlet.java
│   ├── DashboardServlet.java
│   ├── ForumServlet.java
│   ├── UploadServlet.java
│   ├── GradeUpdateServlet.java
│   ├── GradeAnalyticsServlet.java
│   ├── DBConnector.java
│   ├── DBConnectionTest.java
│   └── Sidebar.java
├── src/main/webapp/
│   └── WEB-INF/lib/h2-2.5.252.jar
└── lab-evidence/flaw6-before/DBConnector.java
```

## Security flaws and mitigations

| ID  | Vulnerability                               | CWE      | Risk     | Mitigation                                                                                           |
|-----|---------------------------------------------|----------|----------|------------------------------------------------------------------------------------------------------|
| F1  | Stored XSS in Forum                         | 79       | High     | HTML output encoding and message validation                                                          |
| F2  | Session Fixation and No Timeouts            | 384, 613 | High     | Session ID regeneration and 900-second inactivity timeout                                            |
| F3  | Unrestricted File Upload and Path Traversal | 434, 22  | Critical | PDF extension and header checks, UUID filenames, private storage, path containment and upload limits |
| F4  | Stack Trace Leakage and Log Forging         | 209, 117 | High     | Input whitelisting, generic errors and controlled logging                                            |
| F5  | SQL Injection in Grade Analytics            | 89       | Critical | Positive integer validation and parameterised queries                                                |
| F6  | Hardcoded Database Credentials              | 798, 259 | Critical | Environment variables and rejection of missing credentials                                           |

## Testing and verification

The technical report documents controlled local testing and functional verification.

| Flaw | Expected secure behaviour                                                                                                           |
|------|-------------------------------------------------------------------------------------------------------------------------------------|
| F1   | Forum content is displayed as text; empty or over-2,000-character messages are rejected.                                            |
| F2   | Session identifiers change after authentication; idle sessions expire after 15 minutes.                                             |
| F3   | Unsupported files are rejected; valid PDFs are stored privately using generated filenames. File limit: 10 MB; request limit: 11 MB. |
| F4   | Invalid grade inputs receive generic errors; logs contain validated values or fixed warnings.                                       |
| F5   | Invalid course IDs are rejected; valid course IDs retrieve the expected records.                                                    |
| F6   | Database credentials are obtained externally; missing variables are rejected.                                                       |

Path traversal and unsafe logging demonstrations are simulations. No unauthorised file write or actual audit log alteration is claimed. PDF header checks do not guarantee that a file is malware-free.

## Static application security testing (SAST)

Semgrep 1.189.0 was used with standard Java security rules and five project-specific custom rules covering HTML output, session timeout, public storage, stack traces and hardcoded credentials. SQL injection was assessed using standard rules.

The primary scan findings were manually classified as follows:

| Classification                                       | Count |
|------------------------------------------------------|------:|
| Confirmed (including historical credential evidence) |     5 |
| Duplicate                                            |     1 |
| False positives                                      |     6 |
| Controlled demonstration                             |     1 |
| Total                                                |    13 |

A separate post-mitigation scan was also conducted. Refer to Section 2.7 of the technical report for scan methodology, manual verification, results and limitations.

## Project deliverables

- Vulnerable and secure application source archives
- Technical project report
- Presentation slides
- Security demonstration video
- SAST and testing evidence
- README setup guide

## Security disclaimer

This project is intended solely for authorised academic testing in an isolated local environment. Do not expose the vulnerable application to public networks or use real student records or production credentials. The secure version demonstrates specific mitigations and is not a guarantee of production readiness.

## References

- [OWASP Top 10 (2021)](https://owasp.org/Top10/2021/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [MITRE CWE](https://cwe.mitre.org/)
- [Apache Tomcat](https://tomcat.apache.org/)
- [H2 Database](https://www.h2database.com/)
- [Semgrep documentation](https://semgrep.dev/docs/)

------------------------------------------------------------------------

**Group Mendonia (5) \| TTTN3133 Secure Programming \| UKM**
