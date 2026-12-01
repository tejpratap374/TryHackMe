# Year of the Rabbit
Difficulty: Easy

---

Enumeration

First i began with port scan to identify running services on the host.
```
$ nmap -sV -sC -Pn 10.49.154.117 
```

The results showed three open services:
- 21/tcp — FTP (vsftpd 3.0.2)
- 22/tcp — SSH (OpenSSH 6.7p1 Debian)
- 80/tcp — HTTP (Apache 2.4.10)


Since, anonymous FTP access was not allowed, i tried enumerating the HTTP service on port 0 for further enumeration. A default Apache landing page was there, showing no custom content was hosted at the root.

I ran gobuster against the http site and found /assets directory
```
$ gobuster dir -u http://10.49.154.117/ -w /usr/share/wordlists/dirb/common.txt -x php, txt
```


Investigating this directory revealed two files — a large video file (`RickRolled.mp4`) and a stylesheet (`style.css`). Although the video was a red herring, examining the contents of `style.css` provided a valuable clue: within a comment, it referenced another hidden page at `/sup3r_s3cr3t_fl4g.php`.


After following the hint in `style.css`, I navigated to `/sup3r_s3cr3t_fl4g.php`. When accessed in the browser, the page only displayed a message telling me to _“turn off your JavaScript”_. To bypass the redirect behavior triggered by JavaScript, I instead requested the page using `curl`.

This revealed the raw HTTP response, which included a `Location` header pointing to another hidden directory:

```
/WExYY2Cv-qU
```


Browsing to this directory exposed an image file, `Hot_Babe.png`. I downloaded the file and, upon running the `strings` command against it, I discovered embedded information rather than ordinary image data. This output included the username `**ftpuser**` along with a list of potential passwords, which provided the next foothold for gaining access to the system.

```
$ strings Hot_Babe.png
```

## FTP Access via Hydra

Using the credentials discovered in `Hot_Babe.png`, I created a wordlist of potential passwords for the user `ftpuser`. I then launched Hydra to brute-force the FTP service:

```
$ hydra -l ftpuser -P ftp_pass.txt ftp://10.201.46.16 -V -f
```

Hydra quickly identified the correct password, allowing me to log into the FTP server. Once connected, I enumerated the available files and found one of particular interest: **`Eli's_Creds.txt`**.


After downloading the file, I noticed that its contents were not in a standard format such as plaintext, Base64, or hex. Instead, the data appeared encoded in an unfamiliar way, suggesting that further decoding or analysis would be required to reveal usable credentials.


### Decoding Eli’s Credentials

While exploring the FTP server, I retrieved a file named `Eli's_Creds.txt`. At first glance, the file was not in a common encoding format such as Base64 or hexadecimal. Instead, the contents consisted of repeating symbols like `+ - < > [ ] . ,`.

Through some quick research, I discovered that this syntax belongs to **Brainfuck**, an esoteric programming language designed with only eight commands. I used an online Brainfuck translator ([md5decrypt.net Brainfuck Translator](https://md5decrypt.net/en/Brainfuck-translator/?utm_source=chatgpt.com)) to interpret the code.

The decoded output revealed valid login credentials:

- **User:** `eli`
- **Password:** `DSpDiM1wAEwid`


After obtaining SSH access as `eli`, I attempted to read `user.txt` in Gwendoline’s home directory but was denied due to file permissions. Remembering root’s earlier hint about a “leet s3cr3t hiding place,” I began searching for hidden files and directories that might contain credentials to pivot into Gwendoline’s account.

## Switching to Gwendoline

While enumerating as `eli`, I searched the system for anything matching “s3cr3t” and discovered a hidden directory at `/usr/games/s3cr3t`. Inside was a file containing a note from root that revealed **Gwendoline’s password**. Using this password, I switched users with `su gwendoline` and gained access to her account, allowing me to read the `user.txt` flag.

```
find / -type d -name "*s3cr3t*" 2>/dev/null
```

## Privilege Escalation to Root

While enumerating the `gwendoline` account, I checked sudo privileges and discovered the following configuration:

```
(ALL, !root) NOPASSWD: /usr/bin/vi /home/gwendoline/user.txt
```

This indicated that `gwendoline` could run `vi` as any user except root. However, this configuration was vulnerable to **CVE-2019-14287**, which allows bypassing the `!root` restriction by specifying a numeric user ID of `-1` (interpreted as UID 0).

I executed the following command:

```
$ sudo -u#-1 /usr/bin/vi /home/gwendoline/user.txt
```

Once inside `vi`, I escaped into a shell with:

```
:set shell=/bin/bash  
:shell
```

You can find more details about this `vi` privilege escalation technique on [vi | GTFOBins](https://gtfobins.github.io/gtfobins/vi/#sudo)


This provided me with a root shell, confirmed by running `whoami`. From here, I was able to access `/root` and successfully capture the final `root.txt` flag.

## Conclusion

The _Year of the Rabbit_ room combined web enumeration, steganography, and privilege escalation into a cohesive challenge. By uncovering hidden directories, extracting FTP credentials from an image, and decoding Brainfuck-encoded data, I gained initial access as `eli`. From there, I found Gwendoline’s password in a hidden directory, captured the `user.txt` flag, and finally exploited a misconfigured sudo rule (CVE-2019-14287) with `vi` to escalate to root and obtain the `root.txt` flag.