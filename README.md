# Password-Security
Password strength evaluation using PasswordMeter and Security.org, with analysis and best practices for secure password creation.

 # – Password Security and Strength Evaluation

##  Objective
To understand what makes a password strong and test various passwords using free online strength checkers.

---

## Tools Used
- [PasswordMeter.com](https://passwordmeter.com/)
- [Security.org Password Strength Tool](https://www.security.org/how-secure-is-my-password/)

---

##  Passwords Tested

| Password | Tool Used | Score | Complexity | Crack Time (from Security.org) | Observations |
|-----------|------------|--------|-------------|-------------------------------|---------------|
| `hjyure` | PasswordMeter | 8% | Very Weak | Instant | Only lowercase letters; lacks length and variety |
| `123hy` | PasswordMeter | 33% | Weak | Few seconds | Short and predictable, no uppercase or symbols |
| `TiredCatsJump@Midnight!` | PasswordMeter | 100% | Very Strong | 700 sextillion years | Long passphrase, mix of uppercase, lowercase, and symbols |

---

## Findings

### What Makes a Password Strong
- Minimum 12 characters recommended
- Includes a mix of uppercase, lowercase, numbers, and symbols
- Avoids real words or personal details
- Random structure or long passphrase form
- Unique per account

### Common Password Attacks
- **Brute Force Attack:** Automated guessing of every possible combination.
- **Dictionary Attack:** Uses a list of common words or leaked passwords.
- **Phishing Attack:** Tricks users into revealing their password.
- **Credential Stuffing:** Uses leaked credentials on multiple sites.

### Best Practices
1. Use **12–16+ characters**
2. Include all character types (A–Z, a–z, 0–9, symbols)
3. Avoid predictable patterns like `Name@Year`
4. Use a **Password Manager** to generate and store strong passwords
5. Enable **Multi-Factor Authentication (MFA)**

---

## Conclusion
Password complexity directly impacts resistance to attacks.  
Short, simple passwords can be cracked in seconds, while long, randomized passphrases can take centuries.  
Among the tested samples, **“TiredCatsJump@Midnight!”** demonstrated ideal strength and security.

---


