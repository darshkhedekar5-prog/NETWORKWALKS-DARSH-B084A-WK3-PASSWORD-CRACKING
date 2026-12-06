# NETWORKWALKS-DARSH-B084A-WK3-PASSWORD-CRACKING
# Week 03 – Password Cracking with JTR & Networkwalks Tools
**Intern:** Darsh | **Batch:** B084A | **Organization:** Networkwalks Academy

Hands-on cybersecurity and ethical hacking lab modules completed in an authorized training environment to evaluate PDF password security using local and browser-based password auditing tools.

---

## Project Module 1 (PM1): Password Cracking with John the Ripper & Johnny GUI

### Step 1: Link Johnny GUI to John the Ripper (`john.exe`)
Configured Johnny GUI to point to the `john-1.9.0-jumbo-1-win64` binary executable.
![Johnny Linked to John.exe](WK3-PM1/johnexe.png)

### Step 2: Extract PDF Password Hash
Extracted the `$pdf$` cryptographic hash from the protected PDF file and saved it to [`hash1.txt`](WK3-PM1/hash1.txt).
![Extracted PDF Hash](WK3-PM1/hash.png)

### Step 3: Crack Password Hash in Johnny
Loaded `hash1.txt` into Johnny and executed a dictionary attack to recover the document password.
![Password Cracked in Johnny](WK3-PM1/cracked.png)

### Step 4: Unlock Protected PDF & Capture Flag 1
Entered the recovered password to unlock the target PDF and verified the completion flag.
![Entering Password](WK3-PM1/entering%20pswd.png)
![Flag 1 Captured](WK3-PM1/flag.png)

---

## Project Module 2 (PM2): Password Cracking with Networkwalks Browser Tools

### Step 1: Extract Hash via Networkwalks Hash Calculator
Parsed the PM2 target PDF locally in the browser to extract its `$pdf$` hash string.
![PM2 Hash Extracted](WK3-PM2/hash2.png)

### Step 2: Run Dictionary Attack via Networkwalks Password Cracker
Submitted the extracted hash to the browser-based dictionary cracker to recover the password.
![PM2 Password Cracked](WK3-PM2/cracked2.png)

### Step 3: Unlock PM2 PDF & Capture Flag 2
Unlocked the target document using the cracked password to verify the second flag.
![PM2 Entering Password](WK3-PM2/entering%20pswd2.png)
![Flag 2 Captured](WK3-PM2/flag2.png)
