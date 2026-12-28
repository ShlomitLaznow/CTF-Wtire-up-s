Simple CTF

Beginner level ctf

This is a beginner level ctf that focuses on the simple pentesting style
engagement. It starts with show how important it is to enumerate
information before deciding which tactic to use in case of a real
pentesting scope.

Questions:

How many services are running under port 1000?

Answer: 2

After running a NMAP command with flags -sV (shows the services that use
the open port) and -sC which tells NMAP to also use --script=default.
Such as:

- Service banners and version details

- HTTP page titles and common web paths

- SSH host keys and supported algorithms

- SMB and SMTP details

- Basic vulnerability hints for some services

In this case, we got 2 open ports:

1.  21 Vsftpd 3.0.3

2.  80 Apache httpd 2.4.18

3.  2222 Openssh 7.2p2 (consume port number, which would be important
    later).

<img src="./assets/media/image1.png"
style="width:3.78339in;height:3.00584in" />

What is running on the higher port?

Answer: ssh

As we’ve seen before, port 2222 is a costume OpenSSH port which mean
that to use it, you’ll need to a ssh connection.

What's the CVE you're using against the application?

Answer: CVE-2019-9053

This question was tricky for me because I was looking for this CVE using
a script on NMAP called --script=vuln, but ended up with a very long
list of CVE’s that non of them matched what i was looking for. So, I
opened the web page to look for clues.

Because I knew port 80 was open, I used http://IP_ADDRESS to access the
webpage.

The website is self didn’t have any new information, so I looked for any
hidden pages that might hold the information I was looking for. For that
I used Gobuster (There is also Dirbuster of FFuf which are very good ).

<img src="./assets/media/image2.png"
style="width:6.26806in;height:3.72153in" />

As can be seen, I found a subdomain called /simple, and I investigated.

<img src="./assets/media/image3.png"
style="width:6.26806in;height:2.89236in" />

This is a new web page, with new information. I wanted to know what is
CMS. I looked online and asked ai to give me more information, and I get
the suggestion to use searchsploit "CMS Made Simple" to find the CVE I
was after.

I looked without the version, and I got a lot of results, but I looked
at the website and found a specific version. Which helped me narrow down
the results.

<img src="./assets/media/image4.png"
style="width:3.02126in;height:0.573in" />

<img src="./assets/media/image5.png"
style="width:6.26806in;height:0.93958in" />

And I found the CVE

<img src="./assets/media/image6.png"
style="width:3.83645in;height:1.97731in" />

What's the password?

Answer: secret

To answer the next part, I needed to find more information about the web
page. But not just general information, I needed a username. So, after
learning this web page was vulnerable to this attack, looked inline and
found it on the NIST page.

<img src="./assets/media/image7.png"
style="width:6.26806in;height:0.84931in" />

<img src="./assets/media/image8.png"
style="width:6.26806in;height:2.52083in" />

I downloaded the exploit (WARNING: only do this on a dedicated Vm or
system, never run exploits on your own system).

I first gave the file execution permissions with :

Chmod +x file.py

There was an issue using the exploit, because it was written in Python2,
and the THM attackbox had Python3, I had to convert it to Python3 and
only than it worked. The way it runs is cool to watch.

By running this exploit, I was able to find a username. Which means I
can try and brute force my way to a working password. Just like in the
picture, I already had a hash. So, I had two options, try using commands
like john the ripper to hopefully “crack” this password or use hydra to
find a match by testing many passwords at once.

<img src="./assets/media/image9.png"
style="width:5.0007in;height:0.8647in" />

I tried using John, but it took a long time, so I switched to Hydra. And
was able to find the password.

<img src="./assets/media/image10.png"
style="width:6.26806in;height:2.45764in" />

Where can you login with the details obtained?

Answer: ssh

We already know that from enumerating with NMAP, we saw that port 2222
was open with service for SSH connection.

What's the user flag?

Answer: redacted.

Now we had to take all the information gathered and use it to find the
flag. We know that we have access through SSh, with a username and
password. So, let’s test them.

<img src="./assets/media/image11.png"
style="width:6.26806in;height:2.52014in" />

We have access to the user interface. Now, we need to find the flag.

<img src="./assets/media/image12.png"
style="width:3.65676in;height:1.08348in" />

Is there any other user in the home directory? What's its name?

Answer: sunbath

<img src="./assets/media/image13.png"
style="width:1.58355in;height:1.16683in" />

What can you leverage to spawn a privileged shell?

Answer: vim

<img src="./assets/media/image14.png"
style="width:5.20906in;height:0.7501in" />

What's the root flag?

Answer: redacted.

This command is kind of glitchy, it worked but I had to really test it a
few times before figuring out how to make it do the privilege escalation
properly. But to verify that I was actually root, i used whoami and was
root.

<img src="./assets/media/image15.png"
style="width:5.46951in;height:1.59397in" />

To locate the root flag I used the command

Find / -name root.txt 2/dev/null

<img src="./assets/media/image16.png"
style="width:3.55258in;height:1.69815in" />

This CTF is a good example for the process of gathering information and
using that information to gain access and have an RCE on unauthorised
access.
