# Log Monitoring & Threat Detection using Splunk

## Lab Information

- Attacker Machine (Kali Linux): 192.168.112.130  
- Victim Machine (Ubuntu + Splunk): 192.168.112.120  

This project demonstrates how SSH brute-force attacks can be detected and analyzed using Splunk log monitoring.

---

## 1. Attack Simulation (Hydra)

A brute-force SSH attack was carried out from the Kali Linux machine against the Ubuntu server. The attacker attempted multiple username and password combinations to gain unauthorized access.

Hydra was used to automate this process against the SSH service running on the victim machine.


<img width="835" height="380" alt="hydra ssh login" src="https://github.com/user-attachments/assets/df913145-0155-47a3-bed3-a2c40f1f85b4" /> Hydra ssh brute-force successful


---

## 2. Detecting Failed SSH Login Attempts

In Splunk, authentication logs were analyzed to identify repeated failed login attempts. These failures indicate that someone is attempting to guess valid credentials.

This step helps detect early signs of brute-force attacks targeting the SSH service.



<img width="935" height="416" alt="image" src="https://github.com/user-attachments/assets/78989e39-a04f-451a-95b4-c954b7c77101" /> failed login attempts from the attacker


---

## 3. Identifying the Attacker (Source IP)

The failed login logs were analyzed to determine the origin of the attack. By extracting and grouping IP addresses from the authentication logs, the attacker machine was identified.

This step is important for understanding where the malicious traffic is coming from.

<img width="1899" height="535" alt="Screenshot 2026-04-15 015855" src="https://github.com/user-attachments/assets/c914ff53-31e3-42c2-b159-ff1e8dee8088" /> failed login attempts from attacker ip



---

## 4. Identifying Targeted User Accounts

The logs were further analyzed to determine which usernames were being targeted during the attack. This helps identify whether the attacker is trying common usernames or specific accounts.

This step provides insight into attacker behavior and strategy.

 <img width="959" height="443" alt="Screenshot 2026-04-15 020118" src="https://github.com/user-attachments/assets/97c26293-25b2-40d9-8a9c-6a1e61b45179" /> Targeted User



---

## 5. Detecting Successful Login

After multiple failed attempts, a successful SSH login event was observed in the logs. This indicates that the attacker successfully guessed valid credentials and gained access to the system.

This is a critical security event because it represents a potential system compromise.


<img width="1883" height="455" alt="Screenshot 2026-04-15 015228" src="https://github.com/user-attachments/assets/e3a3f960-ecdb-45bd-96a9-f6964e88b493" /> succesful login attempt


---

## 6. Attack Timeline Analysis

The authentication logs were reviewed chronologically to reconstruct the full attack sequence. This shows the progression from repeated failed login attempts to a successful login.

This helps security analysts understand the full attack lifecycle.


<img width="927" height="407" alt="login_status table" src="https://github.com/user-attachments/assets/624ea848-b9cf-4c1e-bb5a-f7169f7f44c5" /> Brute-force attack timeline



---

## 7. Top Attacker IP Analysis

The logs were analyzed to identify the most active attacking IP address. This helps confirm the primary source of the brute-force activity.

It provides clear evidence of the attacker machine involved.


images/top-attackers.png<img width="1887" height="494" alt="Screenshot 2026-04-15 014855" src="https://github.com/user-attachments/assets/29d28c8f-5654-4057-8d66-a3187333fabf" />



---

## Summary

This project demonstrates how Splunk can be used for security monitoring and threat detection in a simulated SSH brute-force attack scenario.

Key outcomes include:

- Detection of failed SSH login attempts  
- Identification of attacker IP address  
- Analysis of targeted usernames  
- Detection of successful login events
- Basic brute-force detection logic  
- Log-based threat analysis using Splunk  

This workflow reflects real-world SOC log monitoring practices.

---
