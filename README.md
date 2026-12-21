# CS-305-Portfolio

- **Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?**
Artemis Financial (the client) is a consulting company that develops individualized financial plans for its customers such as include savings, retirement, investments, and insurance. Their software requirements included secure communications and data verification. The company wanted me to address their software's security.

- **What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?**
When I found the client's vulnerabilities I was able to patch them well. It is important to code securely so that important information like personally identifiable information (PII) is harder and unfavorable to want to leak as a layer of protection and to make harder to malicious actors to do other kinds of harm. Software security adds a lot of value to a companies well-being because it creates trust between the users and the company; if users do not trust a company, they may not want to use the company's services.

- **Which part of the vulnerability assessment was challenging or helpful to you?**
It was challenging for me to determine what was a false positive for the suppression list and what was genuinely a vulnerability when looking at the dependency check report.

- **How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?**
Layers of security were increased by creating a certificate for HTTPS communication, adding a checksum verification using SHA-512, and running a dependency checker to ensure there are no known vulnerabilities through imported libraries. I think in the future I would use dependency checks most often when assessing vulnerabilities. 

- **How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?**
To make sure the code was functional, I ran tests as I was coding to ensure there were no compilation errors and that the logic was working as intended. When necessary, to prevent program crashes, I used a try/catch to handle errors. To check whether I introduced new vulnerabilities, I ran a dependency check before and after implementing my changes and compared them to make sure I didn't introduce any new vulnerabilities.

- **What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?**
I used the Eclipse IDE to manage the project files and it provided a built-in Java Runtime Environment to be able to test the code as I was implementing new features or patching vulnerabilities. I have used Eclipse since 2021, and I still use it as my go-to Java IDE.

- **Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?**
I may show them my ability to assess vulnerabilities and patch them within the code.
