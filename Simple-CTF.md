# 🌸 Simple CTF Write-up

![Difficulty: Beginner](https://img.shields.io/badge/Difficulty-Beginner-fd79a8?style=for-the-badge)
![Platform: TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-fd79a8?style=for-the-badge)
![Focus: Enumeration](https://img.shields.io/badge/Focus-Enumeration-e84393?style=for-the-badge)

> This beginner-level CTF demonstrates the importance of enumerating a target before choosing an attack strategy. In a real penetration-testing scope, careful discovery is the foundation of every later step.

---

## 🎯 1. Enumeration

### How many services are running under port 1000?

> **Answer: 2**

I ran Nmap with:

- `-sV` to detect service names and versions
- `-sC` to run the default Nmap scripts

```bash
nmap -sV -sC <TARGET_IP>
```

These scripts can reveal information such as service banners, HTTP page titles, SSH host keys, SMB and SMTP details, and common vulnerability hints.

The scan showed three open ports:

| Port | Service | Version |
| ---: | --- | --- |
| 21 | FTP | Vsftpd 3.0.3 |
| 80 | HTTP | Apache httpd 2.4.18 |
| 2222 | SSH | OpenSSH 7.2p2 |

![Nmap enumeration results](./assets/media/image1.png)

### What is running on the higher port?

> **Answer: SSH**

Port `2222` has a custom OpenSSH service. Connecting to this service requires explicitly specifying the port.

```bash
ssh <USERNAME>@<TARGET_IP> -p 2222
```

---

## 🔍 2. Web Enumeration

### What CVE is used against the application?

> **Answer: CVE-2019-9053**

An initial `nmap --script=vuln` scan produced too many unrelated CVEs, so I investigated the web application instead.

Because port `80` was open, I opened `http://<TARGET_IP>` in a browser.

The main page did not contain useful information, so I searched for hidden directories with Gobuster:

```bash
gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirb/common.txt
```

DirBuster and FFUF are also useful alternatives.

![Gobuster directory scan](./assets/media/image2.png)

The scan revealed a `/simple` directory:

![CMS Made Simple directory](./assets/media/image3.png)

The page identified a CMS installation. After checking the site for its version, I searched for exploits for **CMS Made Simple** and narrowed the results to the specific version.

![CMS Made Simple version](./assets/media/image4.png)

![Searchsploit results](./assets/media/image5.png)

The relevant vulnerability was:

**CVE-2019-9053**

![CVE-2019-9053 details](./assets/media/image6.png)

---

## 🔑 3. Password Discovery

### What is the password?

> **Answer: secret**

The next task required a username and a password. I reviewed the CVE details and the public NIST advisory to understand how the exploit worked.

![Exploit information 1](./assets/media/image7.png)

![Exploit information 2](./assets/media/image8.png)

I downloaded the exploit only to a dedicated virtual machine or testing environment.

```bash
chmod +x exploit.py
```

The exploit was written for Python 2, while the TryHackMe attack box used Python 3. After converting the script to Python 3 syntax, it ran successfully and revealed a username.

The exploit also exposed a password hash. I considered two approaches:

1. Use **John the Ripper** to crack the hash.
2. Use **Hydra** to test passwords against the SSH service.

![Password hash](./assets/media/image9.png)

John the Ripper was slow, so I switched to Hydra:

```bash
hydra -l <USERNAME> -P <PASSWORD_LIST> ssh://<TARGET_IP> -s 2222
```

Hydra found the password.

![Hydra password result](./assets/media/image10.png)

### Where can you log in with the obtained credentials?

> **Answer: SSH**

Port `2222` was the only SSH service found during enumeration.

```bash
ssh <USERNAME>@<TARGET_IP> -p 2222
```

---

## 🏁 4. User and Root Flags

### What is the user flag?

> **Answer: redacted**

After verifying the username and password, I connected over SSH:

![Successful SSH connection](./assets/media/image11.png)

I gained access to the user shell and searched for the flag:

![Finding the user flag](./assets/media/image12.png)

### Is there another user in the home directory? What is the name?

> **Answer: sunbath**

![Other user in /home](./assets/media/image13.png)

### What can you leverage to spawn a privileged shell?

> **Answer: vim**

I checked for privilege-escalation opportunities and found that `vim` could be used to obtain a privileged shell.

![Privilege escalation method](./assets/media/image14.png)

### What is the root flag?

> **Answer: redacted**

The privilege-escalation command was initially unreliable and required several attempts before it worked consistently. I confirmed the elevation with:

```bash
whoami
```

The result was `root`.

![Root shell confirmation](./assets/media/image15.png)

To locate the root flag:

```bash
find / -name root.txt 2>/dev/null
```

![Locating root.txt](./assets/media/image16.png)

---

## 🌸 What This CTF Demonstrates

This CTF is a practical example of the penetration-testing process:

1. **Enumerate** open ports and services.
2. **Investigate** exposed web applications.
3. **Identify** vulnerable software and relevant CVEs.
4. **Use** exploitation evidence responsibly in an authorized lab.
5. **Discover** credentials and validate access.
6. **Escalate** privileges and document the final result.
