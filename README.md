# NETWORKWALKS-DARSH-B084A-WK3-PASSWORD-CRACKING
# Week 03 – Password Cracking with JTR & Networkwalks Tools
**Intern:** Darsh | **Batch:** B084A | **Organization:** Networkwalks Academy

Hands-on cybersecurity and ethical hacking lab modules completed in an authorized training environment to evaluate PDF password security using local and browser-based password auditing tools.

---

## Project Module 1 (PM1): Password Cracking with John the Ripper & Johnny GUI

### Step 1: Link Johnny GUI to John the Ripper (`john.exe`)
Configured Johnny GUI to point to the `john-1.9.0-jumbo-1-win64` binary executable.

![Johnny Linked to John.exe](johnexe.png)

### Step 2: Extract PDF Password Hash
Extracted the `$pdf$` cryptographic hash from the protected PDF file and saved it to [`hash1.txt`](hash1.txt).

![Extracted PDF Hash](hash.png)

### Step 3: Crack Password Hash in Johnny
Loaded `hash1.txt` into Johnny and executed a dictionary attack to recover the document password.

![Password Cracked in Johnny](cracked.png)

### Step 4: Unlock Protected PDF & Capture Flag 1
Entered the recovered password to unlock the target PDF and verified the completion flag.

![Entering Password](entering%20pswd.png)

![Flag 1 Captured](flag.png)

---

## Project Module 2 (PM2): Password Cracking with Networkwalks Browser Tools

### Step 1: Extract Hash via Networkwalks Hash Calculator
Parsed the PM2 target PDF locally in the browser to extract its `$pdf$` hash string.

![PM2 Hash Extracted](hash2.png)

### Step 2: Run Dictionary Attack via Networkwalks Password Cracker
Submitted the extracted hash to the browser-based dictionary cracker to recover the password.

![PM2 Password Cracked](cracked2.png)

### Step 3: Unlock PM2 PDF & Capture Flag 2
Unlocked the target document using the cracked password to verify the second flag.

![PM2 Entering Password](entering%20pswd2.png)

![Flag 2 Captured](flag2.png)

---

## Key Security Takeaways
* **Hashing vs. Encryption:** Encryption is a two-way process reversible with the proper key, whereas hashing is a one-way cryptographic function used to verify passwords without storing them in plaintext.
* **Dictionary Attack Vulnerabilities:** Short or common dictionary-based passwords can be recovered within seconds using automated tools, reinforcing the need for long, complex passphrases and multi-factor authentication (MFA).

## Disclaimer
All activities and tools documented in this repository were executed strictly for educational purposes within an authorized lab environment using sample files provided by Networkwalks Academy.
