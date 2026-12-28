# 02 - Authentication, Authorization & Encryption Basics

> [!abstract] Chapter Overview
> Before an Operating System can enforce access control rules, it must first **verify who you are** (**Authentication**) and then determine **what you are allowed to do** (**Authorization**). Underlying both—and protecting data in transit and at rest—is **Encryption**. This chapter covers **Authentication factors & password storage**, **Authorization models (DAC, MAC, RBAC)**, and **Encryption Basics**.

**Previous Chapter:** [[01 - Protection Models, Domains & Access Control]]

---

## 1. Authentication (Verifying Identity)

**Authentication** is the process of proving that a user, process, or system truly is who they claim to be (*"Who are you?"*).

### The Three Authentication Factors
1. **Something You Know (Knowledge):** Passwords, PINs, passphrases, security questions.
2. **Something You Have (Possession):** Hardware security keys (YubiKey), smart cards, smartphone authenticator apps (TOTP/OTP).
3. **Something You Are (Inherence / Biometrics):** Fingerprints, facial recognition, iris scans, voice patterns.

> [!tip] Multi-Factor Authentication (MFA)
> **MFA** (such as 2FA) requires presenting **two or more independent factors** (e.g., Password + Hardware Key). Even if an attacker steals your password, they still cannot log in without your physical device.

### Secure Password Storage: Hashing & Salting
An OS must **never** store user passwords in plaintext. If the password file (`/etc/shadow` on Linux) is leaked, attackers would immediately have every user's password.

1. **One-Way Cryptographic Hashing:**
   * The OS passes the password through a **one-way hash function** and stores only the resulting **hash digest**.
   * At login, the OS hashes the entered password and compares it to the stored hash.
2. **Salting (Defeating Rainbow Tables):**
   * If two users have the same password (`password123`), their hashes would be identical, and attackers could crack them instantly using precomputed lookup tables (**Rainbow Tables**).
   * **Solution:** Generate a unique, random string called a **Salt** for every user, concatenate it with the password (`Password + Salt`), and hash the combined string. Both the `Salt` and `Hash` are stored.
3. **Key Stretching (Slow Hashes):**
   * Modern OSes use intentionally **slow, memory-hard hashing algorithms** (like **Argon2**, **bcrypt**, or **scrypt**) so that brute-forcing millions of guesses per second becomes computationally infeasible.

```mermaid
flowchart LR
    PW["Plaintext Password"] --> COMB((Concatenate))
    SALT["Unique Random Salt"] --> COMB
    COMB --> KDF["Slow Hash Function<br/>(Argon2 / bcrypt)"]
    KDF --> DB["Stored in /etc/shadow:<br/>Salt | Hash Digest"]
```

---

## 2. Authorization (Enforcing Permissions)

Once a user is authenticated, **Authorization** determines **what resources they can access and what actions they can perform** (*"What are you allowed to do?"*).

### Authentication vs. Authorization

| Feature | Authentication (`AuthN`) | Authorization (`AuthZ`) |
| :--- | :--- | :--- |
| **Core Question** | *"Who are you?"* | *"What are you allowed to do?"* |
| **Order** | Happens **first** | Happens **after** successful authentication |
| **Mechanism** | Passwords, Biometrics, MFA, Certificates | ACLs, Capabilities, Roles, Security Policies |
| **Failure Result** | Login rejected (`401 Unauthorized` in HTTP) | Access denied (`403 Forbidden` in HTTP) |

### Three Classic Authorization Models
1. **Discretionary Access Control (DAC):**
   * The **owner** of a resource (file) has full discretion to grant or revoke permissions for other users (e.g., UNIX `chmod`, Windows NTFS permissions).
   * *Weakness:* Vulnerable to Trojan Horses—if a user runs a malicious program, it inherits all of the user's discretionary rights.
2. **Mandatory Access Control (MAC):**
   * Access is strictly enforced by a **central OS security policy** using **security labels/clearances** (e.g., *Top Secret*, *Secret*, *Public*). Even the file owner **cannot** override the policy.
   * *Examples:* **SELinux**, **AppArmor**, military/government systems.
3. **Role-Based Access Control (RBAC):**
   * Permissions are assigned to **Roles** (e.g., `Admin`, `Doctor`, `HR_Manager`) rather than individual users, and users are assigned to roles.
   * *Benefit:* Simplifies administration in large organizations (when an employee changes jobs, simply swap their role).

---

## 3. Encryption Basics

**Cryptography** protects data confidentiality, integrity, and authenticity by transforming readable **Plaintext** into unreadable **Ciphertext** using mathematical algorithms and **Keys**.

### 3.1 Symmetric-Key Encryption (Secret-Key)
* **How It Works:** The **exact same secret key ($K$)** is used for both **encryption** and **decryption**.
* **Algorithms:** **AES** (Advanced Encryption Standard — the modern gold standard), **ChaCha20**, DES *(obsolete)*.
* **Pros:** **Extremely fast**—ideal for encrypting large volumes of data (full-disk encryption like BitLocker/LUKS, TLS session traffic).
* **Cons:** **Key Distribution Problem**—how do two parties securely share the secret key $K$ over an untrusted network?

### 3.2 Asymmetric-Key Encryption (Public-Key)
* **How It Works:** Uses a mathematically linked **Key Pair**:
  * **Public Key ($K_{\text{pub}}$):** Shared openly with everyone.
  * **Private Key ($K_{\text{priv}}$):** Kept strictly secret by the owner.
* **Confidentiality (Encryption):** Anyone can encrypt a message using Bob's **Public Key**, and **only Bob** can decrypt it using his **Private Key**.
* **Algorithms:** **RSA**, **ECC (Elliptic Curve Cryptography)**, **Diffie-Hellman** (for key exchange).
* **Pros:** Completely solves the key-distribution problem.
* **Cons:** **Much slower** ($100\times\text{–}1000\times$ slower than AES).
* **Hybrid Encryption (Real-World Standard, e.g., HTTPS/TLS):** Use **Asymmetric encryption** once at the start to securely exchange a temporary **Symmetric session key**, then use fast **AES** for the rest of the connection!

```mermaid
flowchart LR
    subgraph SYM [Symmetric Encryption]
        direction LR
        P1[Plaintext] -->|Encrypt with Key K| C1[Ciphertext]
        C1 -->|Decrypt with SAME Key K| P2[Plaintext]
    end

    subgraph ASYM [Asymmetric Encryption]
        direction LR
        P3[Plaintext] -->|Encrypt with Bob's Public Key| C2[Ciphertext]
        C2 -->|Decrypt with Bob's Private Key| P4[Plaintext]
    end
```

### 3.3 Cryptographic Hash Functions
A **Cryptographic Hash Function** (e.g., **SHA-256**, **SHA-3**) maps input data of *any* size to a fixed-size output (**Hash / Digest**):
* **One-Way (Pre-image Resistant):** Practically impossible to reverse a hash back into the original input.
* **Collision Resistant:** Practically impossible to find two different inputs that produce the exact same hash.
* **Avalanche Effect:** Changing even 1 bit of the input completely scrambles the output hash.
* *Use Cases:* Verifying file integrity (checksums), password storage, digital signatures.

### 3.4 Digital Signatures & Certificates (PKI)
* **Digital Signature:** Proves **Authenticity** (who sent it), **Integrity** (it wasn't tampered with), and **Non-Repudiation** (sender cannot deny sending it):
  1. Sender hashes the document and **encrypts (signs) the hash with their Private Key**.
  2. Receiver decrypts the signature using the sender's **Public Key** and compares it to their own hash of the document. If they match, the document is 100% authentic!
* **Digital Certificates & Certificate Authorities (CAs):** To prevent attackers from spoofing someone's Public Key, trusted third parties called **Certificate Authorities (CAs)** digitally sign a **Digital Certificate** binding a website's/user's identity to their Public Key.

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why is "Salting" essential when hashing passwords?**
>    * *Answer:* Adding a unique random **Salt** to each user's password ensures that two users with the exact same password produce completely different hashes, defeating precomputed **Rainbow Table** attacks.
> 2. **What is the key difference between DAC (Discretionary Access Control) and MAC (Mandatory Access Control)?**
>    * *Answer:* In **DAC**, individual file owners can freely change permissions on their own files. In **MAC**, a central OS security policy strictly enforces access based on security labels/clearances, and even the file owner cannot override it.
> 3. **Why does HTTPS (TLS) use *both* Asymmetric and Symmetric encryption instead of just one?**
>    * *Answer:* **Asymmetric encryption** solves the key-exchange problem over an untrusted network, but it is too slow for bulk data. Therefore, TLS uses Asymmetric encryption during the handshake to agree on a shared secret key, then switches to fast **Symmetric encryption (AES)** for the actual data transfer.

---

**Next Chapter:** [[03 - OS Threats, Malware & Security Mechanisms]]