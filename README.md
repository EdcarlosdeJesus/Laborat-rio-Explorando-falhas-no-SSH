# Laboratory: Exploring SSH Vulnerabilities


### Tools :hammer_and_wrench:

- Kali Linux :desktop_computer:
- Metasploit :space_invader:
- SSH

➡️ To begin our attack, we will use the `msfconsole` command in Kali to launch Metasploit.

Once Metasploit has started, we will use the `search ssh_login` command to locate the appropriate SSH module.

![image](https://github.com/user-attachments/assets/57d973c5-c81b-4e35-b573-6402abd5589e)

➡️ We will use the first option; this requires files containing usernames and passwords.

➡️ To select this module, simply enter `use auxiliary/scanner/ssh/ssh_login`.

---
➡️ A wordlist was required to perform a brute-force test; therefore, a small list was created specifically for this purpose.

<img src="https://github.com/user-attachments/assets/31ea8c6d-b807-4443-8d8a-de4657784ed6" width="400"/>


---


➡️ After specifying the path to the wordlist and the target IP address, a session was established, allowing communication with the remote server.

![image](https://github.com/user-attachments/assets/7ad93dbe-1e54-4f15-9d21-acafca9056e3)


---
➡️ With the session open, it is possible to navigate within the target system. As shown in the image below, the target IP is displayed, along with the paths that can be accessed within the compromised machine. 

<img src="https://github.com/user-attachments/assets/8bb8343b-918e-4a0b-8af2-5b9bedd4e33e" width="400"/>


<img src="https://github.com/user-attachments/assets/9d10e6ae-20c9-4a7b-93e3-2407212f07f3" width="400"/>
