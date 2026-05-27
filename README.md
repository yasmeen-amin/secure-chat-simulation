# Secure Chat Simulation
## CSE311 - Cryptography and Data Security Lab

**Student Name: ** Yasmeen Ali Amin

---

## Project Description

This project implements a **secure chat simulation** that demonstrates three
cryptographic techniques learned in the lab:

| Technique | Purpose 
|**Diffie-Hellman (DH)** | Securely exchanges a shared secret key
|**AES-128-CBC**	 | Encrypt messages for confidentiality 
|**HMAC-SHA256**	 | Verify message integrity and authenticity 

The program simulates Alice sending a secure message to Bob. It shows:
1. How they agree on a secret key without anyone knowing it
2. How the message is encrypted so no one can read it
3. How integrity is verified to ensure the message wasn't tampered with

---

## How It Works

Alice(Sender) , Bob(Receiver)
||
| Step 1 : Diffie-Hellman Key Exchange |
|-------- Public Key A --------------> |
|<------- Public Key B --------------- |
||
| Both compute same shared secret = 17 |
||
| Step 2: Derive AES key and HMAC key from secret |
||
| Step 3: Encrypt message with AES |
| Step 4: Create HMAC for integrity |
||
| Step 5: Verify HMAC first |
| Step 6: Decrypt if valid |
||
|<-------"Message received"------------|

---

## Requirements

### To run this program, you need: 

- Python 3.6 or higher
- Cryptography library 

### Install the library:

```bash
pip install cryptography  


