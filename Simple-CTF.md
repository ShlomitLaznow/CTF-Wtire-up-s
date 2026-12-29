# Simple CTF

<div align="center">
  <img src="./assets/simple-ctf-banner.svg" alt="Simple CTF" />
</div>

**Difficulty:** Beginner

This beginner-level CTF focuses on a simple penetration-testing workflow.
It demonstrates why enumerating information before choosing an attack
method is important during a real pentesting engagement.

---

## Questions

### 1. How many services are running under port 1000?

> **Answer: 2**

I ran Nmap with `-sV` to identify services and versions, and `-sC` to run
Nmap's default scripts.

```bash
nmap -sV -sC <IP_ADDRESS>
```

The default scripts can provide:

- Service banners and version details
- HTTP page titles and common web paths
- SSH host keys and supported algorithms
- SMB and SMTP details
- Basic vulnerability hints

I found three entries in the scan, including port 2222:

| Port | Service |
| ---: | --- |
| 21 | VSFTPD 3.0.3 |
| 80 | Apache HTTPD 2.4.18 |
| 2222 | OpenSSH 7.2p2 |

The port 2222 result would be important later.

![Nmap service scan](./assets/media/image1.png)

### 2. What is running on the higher port?

> **Answer: SSH**

Port 2222 is a custom OpenSSH port, so it must be accessed using an SSH
connection.

### 3. What CVE is used against the application?

> **Answer: CVE-2019-9053**

The first script I tried was Nmap's `vuln` category:

```bash
nmap --script=vuln <IP_ADDRESS>
```

It produced a long list of CVEs, none of which matched what I was looking
for. I therefore opened the web application and looked for clues.

Because port 80 was open, I visited:

```text
http://<IP_ADDRESS>
```

The main page did not contain useful information, so I searched for hidden
paths with Gobuster. DirBuster and FFUF are also useful alternatives.

```bash
gobuster dir -u http://<IP_ADDRESS> -w <WORDLIST>
```

![Gobuster directory scan](./assets/media/image2.png)

The scan found a `/simple` path.

![CMS Made Simple page](./assets/media/image3.png)

The new page identified the CMS. I searched for information about
`CMS Made Simple` and used SearchSploit to find relevant exploits:

```bash
searchsploit "CMS Made Simple"
```

Searching without a version produced too many results. The website displayed
the CMS version, which let me narrow the search.

![CMS version information](./assets/media/image4.png)

![SearchSploit results](./assets/media/image5.png)

![CVE result](./assets/media/image6.png)

### 4. What is the password?

> **Answer: secret**

The exploit requires a username as well as the target information. I
consulted the NIST page and reviewed the vulnerable application's source
code for the username.

![NIST information](./assets/media/image7.png)

![Exploit information](./assets/media/image8.png)

I downloaded the exploit from the reference page. Only run exploits on an
authorized testing VM or system.

I gave the exploit file execute permissions:

```bash
chmod +x file.py
```

The exploit was written in Python 2, while the TryHackMe attack box used
Python 3. After converting it to Python 3, it ran successfully.

The exploit returned a username and a password hash. I could crack the hash
with John the Ripper or test password candidates with Hydra.

![Username and hash](./assets/media/image9.png)

John the Ripper took too long, so I switched to Hydra and found the password.

![Hydra password result](./assets/media/image10.png)

### 5. Where can you log in with the obtained details?

> **Answer: SSH**

The Nmap scan had already shown that port 2222 offered an SSH service.

### 6. What is the user flag?

> **Answer: redacted**

With the username and password, I connected to the target over SSH:

```bash
ssh -p 2222 <USERNAME>@<IP_ADDRESS>
```

![SSH login](./assets/media/image11.png)

I had access to the user shell and began searching for the user flag.

![User directory](./assets/media/image12.png)

### 7. Is there another user in the home directory? What is the name?

> **Answer: sunbath**

![Home directory contents](./assets/media/image13.png)

### 8. What can you leverage to spawn a privileged shell?

> **Answer: vim**

![Privilege escalation method](./assets/media/image14.png)

### 9. What is the root flag?

> **Answer: redacted**

The privilege escalation command was initially unreliable, so I tested it
several times before getting it right. I verified the elevated shell with:

```bash
whoami
```

The output confirmed that I was root.

![Root shell verification](./assets/media/image15.png)

To locate the root flag:

```bash
find / -name root.txt 2>/dev/null
```

![Root flag location](./assets/media/image16.png)

---

## Summary

This CTF demonstrates a complete workflow: gathering service information,
finding an exposed web application, identifying a vulnerable CMS, exploiting
it, recovering credentials, gaining SSH access, and escalating privileges.
