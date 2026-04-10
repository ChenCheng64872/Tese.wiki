## 1) Aggregated Data

Data was grouped by `size_bytes` and the following statistics were computed for encryption, decryption, and energy:

- Mean  
- Median  
- Min  
- Max  
- Standard deviation  

All per-size aggregated tables are available in the workbook (one sheet per algorithm).

---

## 2) Intra-Category Comparison

### Classical Symmetric

| Algorithm | Relative Result |
|----------|----------------|
| AES-GCM | Fastest overall, lowest energy overall |
| ChaCha20 | Second-fastest overall, best timing stability |
| AES-CBC | Slowest and less energy-efficient than AES-GCM |

**Trend:**  
AES-GCM is the strongest classical baseline. It dominates throughput across most message sizes and has the lowest energy consumption.

---

### Hybrid

| Algorithm | Relative Result |
|----------|----------------|
| RSA Hybrid | Slightly faster overall |
| ElGamal Hybrid | Slightly lower energy, more stable |

**Trend:**  
Hybrid schemes are very close in performance. RSA Hybrid leads in speed, while ElGamal is more stable and energy-efficient.

---

### Lightweight Cryptography

| Algorithm | Relative Result |
|----------|----------------|
| Ascon | Clearly the best lightweight option |
| Xoodyak | Second-best, but behind Ascon |
| GIFT-COFB | Much slower and more energy-hungry |
| Grain-128AEAD | Slower but very stable |
| Elephant | Slowest and highest energy |

**Trend:**  
The lightweight category is not uniformly efficient. Ascon is competitive, while others lag significantly on this platform.

---

## 3) Cross-Category Comparison

### Classical vs Lightweight

Using category averages:

- Encryption: Classical is ~10–11× faster  
- Decryption: Classical is ~6–7× faster  
- Energy: Classical uses ~7–8× less  

**Key observations:**

- Ascon significantly outperforms other lightweight algorithms  
- Ascon beats AES-CBC across all sizes (encryption)  
- Ascon does **not** outperform AES-GCM  

**Takeaway:**

- Lightweight (category): ❌ worse  
- Ascon (individual): ✅ competitive  

---

### Lightweight vs Hybrid

- Encryption: Lightweight is ~7.3× slower  
- Decryption: Lightweight is ~4.0× slower  
- Energy: Lightweight uses ~4.8× more  

**Insight:**  
Lightweight cryptography is not inherently faster or more efficient in this benchmark environment.

---

## 4) Scaling Analysis

### Overall Behavior

- Most algorithms show **near-linear scaling**
- R² ≈ 0.999 for encryption and decryption
- Performance stabilizes as message size increases

---

### Best Scaling

Algorithms with best throughput:

1. AES-GCM  
2. ChaCha20  
3. Ascon  
4. AES-CBC  
5. Hybrid schemes  

---

### High Overhead Algorithms

- Elephant  
- GIFT-COFB  
- Grain-128AEAD  
- Xoodyak (moderate)  

**Issues:**

- High fixed cost (intercept)
- High per-byte cost (slope)

Result:
- Slow startup  
- Poor scaling  

---

## 5) Crossover Points

### Meaningful

- Ascon surpasses AES-CBC (all sizes)
- Ascon often matches or beats AES-CBC in energy

---

### No Practical Crossover

- No lightweight algorithm surpasses AES-GCM
- Slower lightweight algorithms never catch up at larger sizes

---

## 6) Stability and Anomalies

### Stability

Energy variability is negligible, so timing variability was used.

**Most stable:**

- Classical: ChaCha20  
- Hybrid: ElGamal  
- Lightweight: Grain-128AEAD, Elephant  

**Note:** Stability ≠ efficiency

---

### Anomalies

Observed at small sizes (1 KB, 2 KB):

- High variance in measurements
- Affects:
  - AES / AES-GCM / ChaCha20
  - Ascon / Xoodyak  

**Causes:**

- Setup overhead
- Cache warm-up
- Timer noise
- Scheduler interference

---

## 7) Key Insights

### Lightweight Crypto Performance

- Designed for constrained devices
- Not optimized for this benchmark environment

**Observed:**

- Ascon performs well  
- Others incur higher computational costs  

**Conclusion:**

> "Lightweight" refers to footprint, not guaranteed speed.

---

### AEAD Impact

- AES-GCM and Ascon are AEAD
- Both are top performers

**Conclusion:**

- Authentication overhead is minimal
- AEAD is efficient and practical

---

### Trade-Offs

- AES-GCM: best overall balance  
- ChaCha20: strong and stable software performance  
- AES-CBC: outdated (no authentication + slower)  
- Ascon: best lightweight option  
- Hybrid: necessary but costly  
- Other LWC: limited practical advantage here  

---

## 8) Practical Implications

### Mobile / Battery Systems

- AES-GCM (best overall)
- Ascon (lightweight AEAD)
- ChaCha20 (stable alternative)

---

### IoT / Embedded

- Ascon is the most reliable lightweight choice
- Performance depends heavily on platform

---

### Hybrid Usage

- Use only for key exchange
- Not suitable for bulk encryption

---

## 9) Final Conclusions

- AES-GCM is the overall winner
- Ascon is the only competitive lightweight algorithm
- Lightweight crypto does not outperform classical crypto as a category
- AEAD is not a performance bottleneck
- Most algorithms scale linearly
- Small message sizes show measurement noise
- High-overhead lightweight algorithms remain inefficient at all sizes

---

## Key Recommendations

- AES-GCM → general-purpose encryption  
- Ascon → lightweight environments  
- ChaCha20 → consistent software performance  

---

## Bullet-Point Insights

- AES-GCM combines speed, energy efficiency, and authentication
- Ascon stands out among lightweight algorithms
- Lightweight averages are misleading due to weaker algorithms
- Hybrid performance is closer to classical than lightweight averages
- Small payloads are dominated by overhead
- Energy measurements are effectively deterministic