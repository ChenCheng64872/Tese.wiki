#  Classical vs Lightweight

This table compares the cryptographic algorithms implemented in this project, including both classical and NIST Lightweight Cryptography (LWC) candidates.

---

## Comparison Table

| Algorithm | Type | Security Level | Authentication | Nonce Required | Misuse Resistance | Design Type | Typical Use | Notes |
|----------|------|---------------|----------------|----------------|------------------|------------|------------|------|
| AES-CBC | Block cipher mode | 128-bit |  No | IV required |  Low | Block cipher (AES) | Legacy systems | Requires MAC → insecure alone |
| AES-GCM | AEAD | 128-bit |  Yes | Unique IV required |  Very low | Block + GHASH | TLS, HTTPS | IV reuse = catastrophic |
| ChaCha20 | Stream cipher | 128-bit |  No (needs Poly1305) | Nonce required |  Low | Stream cipher | Mobile/QUIC | Must be combined with MAC |
| RSA Hybrid | Asymmetric + symmetric | ~112–128-bit |  Yes | No nonce (RSA part) |  High | Number theory | Key exchange | Slow for large data |
| ElGamal Hybrid | Asymmetric + symmetric | ~112–128-bit |  Yes | Randomness required |  High | Number theory | Academic | Larger ciphertext |
| **Ascon-AEAD128** | AEAD (LWC winner) | 128-bit |  Yes | Unique nonce |  Higher | Permutation-based | IoT, embedded | NIST standard |
| **Elephant** | AEAD (LWC finalist) | 128-bit |  Yes | Unique nonce |  Moderate | Permutation + masking | IoT | Very lightweight |
| **Gimli** | AEAD / permutation | 128-bit |  Yes | Unique nonce |  Moderate | Permutation-based | Embedded | Simple design |
| **Grain-128AEAD** | AEAD | 128-bit |  Yes | Unique nonce |  Lower | Stream cipher-based | Hardware/IoT | Efficient in hardware |
| **GIFT-COFB** | AEAD | 128-bit |  Yes | Unique nonce |  Lower | Block cipher (GIFT) | IoT devices | Sensitive to misuse |

---

## Key Insights

### Security Level
All evaluated algorithms provide approximately **128-bit security**, meaning they are equivalent in theoretical cryptographic strength.

---

### Misuse Resistance

- **Higher robustness:** Ascon, Elephant, Gimli  
- **Lower robustness:** AES-GCM, GIFT-COFB, Grain-128AEAD  

Nonce reuse is particularly dangerous for AES-GCM and similar constructions, while lightweight designs like Ascon are more resilient in misuse scenarios.

---

### Design Differences

| Design Type | Algorithms | Implications |
|------------|-----------|-------------|
| Permutation-based | Ascon, Gimli, Elephant | Simpler design, smaller attack surface |
| Block cipher-based | AES-GCM, GIFT-COFB | Efficient but sensitive to misuse |
| Stream cipher-based | ChaCha20, Grain-128AEAD | Fast but highly nonce-dependent |

---

###  Classical vs Lightweight Cryptography

| Category | Algorithms |
|---------|-----------|
| Classical | AES, RSA, ElGamal |
| Lightweight | Ascon, Elephant, Gimli, Grain-128AEAD, GIFT-COFB |

Lightweight cryptography is designed for:
- low-power devices
- embedded systems
- IoT environments

---

## Conclusion

Although all evaluated algorithms provide similar theoretical security levels (≈128-bit), they differ significantly in robustness and design.

Permutation-based lightweight algorithms such as **Ascon**, **Gimli**, and **Elephant** offer improved simplicity and better resistance to misuse compared to traditional schemes like **AES-GCM**.

Among all candidates, **Ascon** provides the best balance between:
- strong security guarantees  
- implementation simplicity  
- robustness under misuse  

This is one of the key reasons it was selected as the **NIST Lightweight Cryptography standard**.

---