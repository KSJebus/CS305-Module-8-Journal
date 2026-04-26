# CS305-Module-8-Journal

## Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?
Artemis Financial is an example of a firm providing financial services. This business required modifications to be made to the website’s application in order to enhance security measures. The key challenge faced by Artemis Financial was that there were no adequate security measures to protect data from any form of interceptions or manipulation during the transfer process.

## What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?
One such thing that was accomplished rather nicely was the proper choice of standard cryptographic algorithms, namely AES-256 encryption and SHA-256 checksums, and explaining in detail why such choices were the right ones for a financial application. Secure programming is important as software bugs in financial programs pose security risks, which would result in thousands of clients becoming victims of fraud or even face other severe issues. In regard to the Artemis Financial firm, software security would benefit the company directly, as it would increase its reputation and stability.

## Which part of the vulnerability assessment was challenging or helpful to you?
In terms of difficulty and benefit, the dependency-check report ranked highest on both scales. It was difficult since there was a need for keen analysis to be able to tell which were security threats and which were not. Nevertheless, this was very educative since it gave me insight into the potential for open source libraries to be a risk to my application's security. Something that I may not have been able to know if I performed a simple manual code review.

## How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?
Enhancement in security was done using layers. This was achieved by moving the app from HTTP to HTTPS on port 8443, creation of an SSL certificate, use of AES-256 encryption, and implementation of SHA-256 hash check for data integrity. Future projects could make use of OWASP dependency-check and static code analysis tools to determine any vulnerability that might be present. The mitigation tool to use will be decided based on the exploitability of the identified risk.

## How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?
In order to verify if the program functions properly, the application was executed, and its proper functioning was verified by ensuring that there were no errors in the process. This process also included verification of HTTPS loading through the use of the web browser to guarantee that all processes had been done correctly without breaking existing functionalities.

## What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?
Post-refactoring, the Vulnerability Scanner, OWASP Dependency-Check tool was executed once again to obtain the report on vulnerabilities to be compared against the baseline. This step was undertaken in order to ensure that no new vulnerabilities are found as a result of the updates performed. To verify this, secondary testing steps included running the application and evaluating its results once more to ensure its stability.

## Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?
The technologies and methods employed include AES-256 and SHA-256 encryption, HTTPS/TLS setup, SSL certificate creation, and OWASP Dependency-Check scanning; all of these are highly relevant within the industry and applicable to similar tasks going forward. Should I be hired at some point in the future, this assignment could easily serve as an example of a valuable project in my portfolio that demonstrates practical skills in developing software securely, from vulnerability assessment to encryption deployment and verification.
