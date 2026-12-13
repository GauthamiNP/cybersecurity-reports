# Cybersecurity Papers

Papers I wrote for **CS 573 (Cybersecurity)** in my Master's in Computer Science at **Stevens Institute of Technology**, Spring 2026. One looks at how modern messaging apps encrypt messages end to end; the other is a practical security plan for a small bank.

## Papers

### 1. End-to-End Encryption in Modern Messaging: The Double Ratchet and Diffie-Hellman Algorithm in the Signal Protocol

📄 [Read the paper (PDF)](signal-protocol-double-ratchet.pdf)

How the Signal Protocol, which also secures WhatsApp and Facebook Messenger's Secret Conversations, keeps messages private even from the server that carries them. The paper explains:

- **Diffie-Hellman key exchange**: how two people agree on a secret over a public channel
- **KDF chains and the Symmetric-Key Ratchet**: a new key for every message, deleted after use
- **The Diffie-Hellman Ratchet and Double Ratchet**: how the system refreshes all its keys and recovers after a breach
- **The X3DH handshake**, walked through step by step in an Alice-and-Bob example
- Security properties (forward secrecy, post-compromise security, deniability), limitations such as metadata exposure, and a comparison with HTTPS-style encryption

**Topics:** cryptography, end-to-end encryption, Signal Protocol, Double Ratchet, Diffie-Hellman, forward secrecy

### 2. Practical First-Week Recommendations to Improve the Cybersecurity Program of a Small Regional Bank

📄 [Read the paper (PDF)](bank-cybersecurity-recommendations.pdf)

A report to a bank's Chief Information Security Officer on what to fix first with a small team and a limited budget. It covers:

- The bank's most likely threats: phishing, account takeover, ransomware, wire fraud and vendor incidents
- Lessons from real incidents: the Capital One breach, the Bangladesh Bank SWIFT heist and the ICBC Financial Services ransomware attack
- Six priorities: asset inventory, identity and MFA, patching, logging and monitoring, ransomware resilience, and vendor oversight
- A prioritized remediation table and a **30-60-90 day roadmap**
- An incident response workflow (detect, contain, eradicate, recover)
- Regulatory requirements from the FFIEC, FDIC and OCC, including the 36-hour incident notification rule

**Topics:** risk assessment, security program planning, incident response, banking regulation, NIST CSF

## Author

**Gauthami Nonavinakere Prakash**
[GitHub](https://github.com/GauthamiNP) · [LinkedIn](https://www.linkedin.com/in/gauthami-nonavinakere-prakash-83094631a/)
