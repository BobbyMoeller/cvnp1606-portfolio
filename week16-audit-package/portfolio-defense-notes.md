# Portfolio Defense Notes — CVNP1606

**Author:** Bobby Moeller  
**Course:** CVNP1606  
**Date:** [12/17/2026]  

---

## 1. Walk me through the most complex ticket you resolved this semester.

The most complex ticket this semester would be the week 9 midterm service desk. This was because the differnece between the user symptoms and the actual state of the local machine. Rather than dealing with a broken system as was expected, the challenge was investigating and proving a that the workstation was actually healthy without dismissing the users reports. To do this I investigated Ticket A by checking Local Users and Groups (lusrmgr.msc), but found the  account didnt exist on the local machine and no accounts were locked. Then I opened Task Manager for Ticket B to find the heavy process, but found the CPU and Memory were actually running at perfectly normal levels. Then I checked Device Manager for Ticket C to fix the driver, but the High Definition Audio Device was functioning perfectly with no yellow warning icons. Then lastly I ran ipconfig /all and a ping test in PowerShell for Ticket D, which resulted in 100% success rates, proving the network and routing were fully operational. 

---

## 2. What is the difference between endpoint security policies and security baselines in Intune?

Endpoint security polices are single-area policies like Firewall, Antivirus, or BitLocker, that will start out blank but can be modified to your needs. While a security baseline are pre-configured templates from Microsoft that have a buch of recommended settings across multiple categories to help you establish a strong security pressance on your devices quickly so you can have time to either fine tune them or make your own.

---

## 3. How would you prove to an auditor that a managed device is compliant?

First I would check the policy settings and group scope and document that the device matches those. Then I would pull the compliance report to show that it met all of it's compliance checks. Then I would document the output of a powershell comand such as "Get-MpComputerStatus" to show that these settings are active in the device itself.

---

## 4. Describe a time you had to choose between fixing something quickly and doing it correctly.

Like when there was no errors in the week 9 lab, I could've just said that it was an healthy machine, which would be the quick fix. But instead I tested every problem, and documented how to was healthy to not dismiss the users concerns.

---

## 5. What would you do in the first 30 days of a help desk role at an MSP?

The first 2 weeks I would try to learn as much about how they do their work, since most places each have a differnt way for getting the same thing completed. Then for the rest of the month, I would try to get as much input as possible to see where I can improve and to be the type of employee that business would need.