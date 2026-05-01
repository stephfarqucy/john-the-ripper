# John the Ripper Password Cracking in Incident Response

A walkthrough of how John the Ripper is used to recover passwords from hashes and from password-protected files, with five hands-on demos and notes on where this fits into incident response work.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Project Relevance](#project-relevance)
3. [Methodology](#methodology)
4. [Results](#results)
5. [Conclusion](#conclusion)
6. [Repository Structure](#repository-structure)
7. [References](#references)

---

## Project Overview

This project is a hands-on look at John the Ripper, a password cracking tool that's been around since 1996 and still shows up in pretty much every IR analyst's toolkit today. The goal wasn't just to "crack some passwords" it was to understand how password cracking actually fits into the work of an incident responder, and what the results say about modern password security.

I ran five different demos that cover the main use cases:

- Cracking raw MD5 hashes with a wordlist
- Recovering the password from an encrypted ZIP archive
- Doing the same with a password-protected PDF
- Using rules to crack a password that isn't in the wordlist
- A brute force attack against a short password

Each demo represents a real-world scenario an analyst might encounter from a leaked password database to a locked piece of forensic evidence.

---

## Project Relevance

Password cracking has a reputation as an "attacker tool," but in practice defenders use it just as much. Here's where John the Ripper actually shows up in the incident response lifecycle:

**Preparation**  Security teams run audits against their own user databases looking for weak credentials. The idea is to find them before an attacker does.

**Detection & Analysis** When hashes are recovered from a compromised system, analysts crack them to figure out the blast radius. Did the attacker walk away with intern credentials, or did they get the CFO's password?

**Containment & Eradication** If an admin account was cracked in seconds, that account needs to be reset right away. Knowing which credentials are weak helps responders prioritize.

**Post-Incident Activity** The audit results drive policy changes after the fact: longer minimum lengths, MFA requirements, banned password patterns.

The tool itself is open-source, supports over 300 hash formats, runs on Windows/Linux/macOS, and is bundled into IR-focused distributions like Kali and SIFT. That's why it's worth understanding even if you never plan to "attack" anything — it's part of the standard kit.

### Why I picked this tool

I wanted something with real practical depth. JTR isn't a one-trick app it does hashes, files, rules, brute force, and it forces you to actually understand what a hash is and how encryption gets applied to files. Working through it gave me a better grasp of how attackers think and how defenders should respond.

---

## Methodology

### Environment

Everything was done on Windows 11 using Command Prompt (no WSL, no Linux VM). The point was to keep it accessible anyone with a Windows machine can replicate this.

| Component | Version / Source |
|---|---|
| Operating system | Windows 11 |
| John the Ripper | Jumbo v1.9.0 (win64) |
| Perl interpreter | Strawberry Perl (needed for `pdf2john.pl`) |
| Archive tool | 7-Zip |
| PDF encryption | iLovePDF (free online tool) |

### Setup

**1. Download John the Ripper Jumbo for Windows**

Grabbed the win64 build from https://www.openwall.com/john/ and extracted the zip to my Desktop. Everything happens inside the `run/` folder that's where the executables and helper scripts live.

**2. Verify it works**

Opened Command Prompt and navigated into the `run` folder:

```
cd C:\Users\<username>\Desktop\john\john-1.9.0-jumbo-1-win64\run
```

Running `john.exe` with no arguments brought up the help menu, which confirmed the tool was working. (Note: the `--version` flag doesn't work on this Windows build, which threw me off at first.)

**3. Install Strawberry Perl**

`pdf2john` ships as a Perl script (`.pl`), not an executable, so Perl has to be installed for it to run. Got Strawberry Perl from https://strawberryperl.com/, ran the installer with all defaults, and confirmed it worked with `perl --version`.

**4. Install 7-Zip**

Used 7-Zip to create the password-protected test ZIP for Demo 2. Standard install from https://www.7-zip.org/.

**5. Build a wordlist**

Created a small `mywords.txt` file inside the `run` folder with a handful of common passwords:

```
password123
letmein
Tr0ub4dor
secret123
hello
Secret123
```

A small wordlist was deliberate I wanted the demos to be fast and predictable, not realistic. Using `rockyou.txt` (14 million entries) would have cracked everything but taken longer to demonstrate. The principle is the same.

### Workflow

Every demo follows the same shape:

1. **Input** a hash file, an encrypted ZIP, or an encrypted PDF
2. **Extract a hash** if needed, using `zip2john.exe` or `pdf2john.pl`
3. **Run the attack** wordlist, rules, or incremental
4. **Show the result** with `john.exe --show`
5. **Save the log** for the writeup

---

### Demo 1 Wordlist Attack on MD5 Hashes

The classic scenario: an attacker has dumped MD5 hashes from a compromised user database and wants to know which ones they can crack.

Created the hash file with three known users using `echo` redirects:

```
echo alice:482c811da5d5b4bc6d497ffa98491e38> hashes.txt
echo bob:0d107d09f5bbe40cade3de5c71e9e9b7>> hashes.txt
echo carol:5d41402abc4b2a76b9719d911017c592>> hashes.txt
```

Those are the MD5 hashes of `password123`, `letmein`, and `hello`. Then ran the wordlist attack:

```
john.exe --wordlist=mywords.txt --format=raw-md5 hashes.txt
john.exe --show --format=raw-md5 hashes.txt
```

> Note: I had to specify `--format=raw-md5` explicitly. Without it, JTR's auto-detection guessed wrong (it thought the hashes were LM hashes from old Windows systems) and tried to crack them with the wrong algorithm.

All three passwords cracked instantly.

![Demo 1](screenshots/demo1_wordlist.png)

---

### Demo 2 Password-Protected ZIP

Forensic-style scenario: a locked ZIP file recovered from a suspect's machine.

Created a quick text file to put inside the ZIP:

```
echo this is secret evidence > secret.txt
```

Used 7-Zip to create the encrypted archive with the password `letmein`:

```
"C:\Program Files\7-Zip\7z.exe" a -pletmein protected.zip secret.txt
```

Then extracted the hash from the ZIP and cracked it:

```
zip2john.exe protected.zip > zip_hash.txt
john.exe --wordlist=mywords.txt zip_hash.txt
john.exe --show zip_hash.txt
```

> A side note on `zip2john`: the name is a little misleading. It's not "cracking the ZIP"  it's pulling the encrypted bits out of the ZIP and reformatting them into a hash that John can attack. The actual cracking still happens in John itself.

Output: `letmein (protected.zip/secret.txt)` cracked in under a second.

![Demo 2](screenshots/demo2_zip.png)

---

### Demo 3  Password-Protected PDF

Same idea as Demo 2, but with a PDF. This one had a setup wrinkle worth documenting.

I tried to create a password-protected PDF in Microsoft Word first by setting a password and exporting to PDF, but Word's password protection only applies to the `.docx` itself  it doesn't carry over when you save as PDF. I worked around this by using **iLovePDF**, a free online PDF protection tool, with the password set to `hello`.

Then ran:

```
perl pdf2john.pl protected.pdf > pdf_hash.txt
john.exe --wordlist=mywords.txt pdf_hash.txt
john.exe --show --format=PDF pdf_hash.txt
```

Output: `hello (protected.pdf)`  cracked in under a second.

![Demo 3](screenshots/demo3_pdf.png)

---

### Demo 4  Wordlist + Rules Attack

This one is the most interesting from a defender's perspective. It cracks passwords that aren't in the wordlist by mutating the words automatically.

I created an MD5 hash for the password `Password123` (capital P, which is not in my wordlist):

```
echo dave:42f749ade7f9e195bf475f37a44cafcb> rules_hash.txt
```

Then ran John with the rules engine turned on:

```
john.exe --wordlist=mywords.txt --rules=All --format=raw-md5 rules_hash.txt
john.exe --show --format=raw-md5 rules_hash.txt
```

The `--rules=All` flag tells John to try every transformation it knows on each word  capitalizing the first letter, swapping letters for symbols (`a`→`@`, `o`→`0`), appending numbers, and so on. So `password123` becomes `Password123`, `PASSWORD123`, `p@ssw0rd123`, `Password123!`, and dozens of other variants.

It cracked `Password123` in about a second. The implication: a password that satisfies most corporate "must contain a capital and a number" policies got cracked instantly because the rules engine predicted the exact pattern.

![Demo 4](screenshots/demo4_rules.png)

---

### Demo 5  Brute Force / Incremental

The last resort: trying every possible character combination, no wordlist needed.

Created a hash for the 3-character password `abc`:

```
echo eve:900150983cd24fb0d6963f7d28e17f72> brute_hash.txt
```

Then ran incremental mode:

```
john.exe --incremental --format=raw-md5 brute_hash.txt
john.exe --show --format=raw-md5 brute_hash.txt
```

Cracked `abc` in about 4 seconds at roughly 17,000 attempts per second.

The point of this demo isn't that it's fast it's that it has hard limits. A 3-character password cracks instantly. A 9-character random password would take roughly a million years on the same hardware. Length is the most reliable defense against brute force.

![Demo 5](screenshots/demo5_brute.png)

---

## Results

| Demo | Target | Attack Mode | Password(s) Recovered | Time |
|---|---|---|---|---|
| 1 | MD5 hashes (×3) | Wordlist | `password123`, `letmein`, `hello` | < 1 sec |
| 2 | ZIP archive | Wordlist | `letmein` | < 1 sec |
| 3 | PDF document | Wordlist | `hello` | < 1 sec |
| 4 | MD5 hash | Wordlist + Rules | `Password123` | ~1 sec |
| 5 | MD5 hash | Brute Force | `abc` | ~4 sec |

### What stood out

- Every wordlist password fell in under a second, regardless of whether it was a raw hash, a ZIP, or a PDF. The container doesn't matter the password is the weak link.
- Rules cracked a password that wasn't in the wordlist. That has policy implications: rules like "must include an uppercase letter and a number" are essentially the patterns attackers automate.
- Brute force is brutal at short lengths and effectively impossible at long ones. Every additional character multiplies the attacker's work exponentially.
- JTR processed ~17,000 attempts per second on a regular consumer laptop. Real attackers using GPUs hit billions per second.

---

## Conclusion

A few things I'm taking away from this project:

**Weak passwords offer no protection.** Doesn't matter if it's a hash, a ZIP, or a PDF if the password is in a wordlist, it's already cracked. The format isn't what's protecting the data. The password is.

**Complexity rules aren't enough on their own.** `Password123` checks every "complex password" box on most policies and it cracked in a second. Length and unpredictability matter more than the alphabet soup of required character types. NIST has actually moved this direction in their recent guidance longer minimums, no mandatory periodic resets.

**File encryption is only as strong as its password.** ZIP and PDF encryption use real cryptographic algorithms, but a weak password makes the math irrelevant.

**Length is the win condition for defenders.** A truly random 12+ character password resists brute force for millions of years on consumer hardware. Password managers exist for a reason.

**Understanding offensive tools makes you better at defense.** Knowing how JTR works helps me think about detection what would hash dumping look like in EDR logs? What would a brute force attempt look like in authentication logs? You can't defend against what you don't understand.

### What I'd do differently / future improvements

- **GPU acceleration.** I ran everything on CPU. With OpenCL or CUDA support, JTR can hit speeds closer to what real attackers see.
- **Use rockyou.txt.** A 14-million-entry wordlist would be more realistic than my 6-entry one. The fundamentals don't change but the scale would.
- **Add Windows NTLM hashes.** Most real-world IR work involves NTLM hashes from the SAM database. That'd make the project closer to what I'd actually do as an analyst.
- **Try Kerberoasting.** Pulling service tickets from Active Directory and cracking them offline is one of the most common modern attacker techniques and JTR handles it natively.

---

## Repository Structure

```
john-the-ripper-ir/
├── README.md
├── hashes/
│   ├── hashes.txt           # Raw-MD5 hashes for Demo 1
│   ├── zip_hash.txt         # Hash extracted from the ZIP
│   ├── pdf_hash.txt         # Hash extracted from the PDF
│   ├── rules_hash.txt       # Hash for the rules demo
│   └── brute_hash.txt       # Hash for the brute force demo
├── files/
│   ├── protected.zip        # Test ZIP, password: letmein
│   └── protected.pdf        # Test PDF, password: hello
├── wordlists/
│   └── mywords.txt          # Custom wordlist used in demos
├── logs/
│   ├── demo1_wordlist.log
│   ├── demo2_zip.log
│   ├── demo3_pdf.log
│   ├── demo4_rules.log
│   └── demo5_brute.log
└── screenshots/
    ├── demo1_wordlist.png
    ├── demo2_zip.png
    ├── demo3_pdf.png
    ├── demo4_rules.png
    └── demo5_brute.png
```

---

## References

- John the Ripper documentation — https://www.openwall.com/john/doc/
- John the Ripper Jumbo on GitHub — https://github.com/openwall/john
- NIST SP 800-61 Rev. 2 (Computer Security Incident Handling Guide) — https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf
- Strawberry Perl — https://strawberryperl.com/
- 7-Zip — https://www.7-zip.org/
- iLovePDF — https://www.ilovepdf.com/protect-pdf

