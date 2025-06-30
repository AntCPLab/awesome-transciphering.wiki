###  Security Tutorials  
**Objective**: Provide in-depth explanations of symmetric cipher principles, implementations, and security analyses, covering stream ciphers, block ciphers, and finite-field-based ciphers (F_p ciphers).  

---

###  Stream Ciphers  
####  [Kreyvium](https://eprint.iacr.org/2015/113)  
**Designers**: Anne Canteaut, Sergiu Carpov, Caroline Fontaine, Tancrède Lepoint, María Naya-Plasencia, Pascal Paillier, and Renaud Sirdey

**Year**: 2015  
**Key Features**:  
- A nonlinear combinatorial generator based on Linear Feedback Shift Registers (LFSRs).  
- Achieves a high throughput of **12 cycles/byte**, optimized for hardware implementations.  
- **Security**: Resists algebraic attacks and time-memory trade-off attacks (as analyzed in [Massive Superpoly Recovery with a Meet-in-the-middle Framework -- Improved Cube Attacks on Trivium and Kreyvium
](https://eprint.iacr.org/2024/342)).  

####  [Filter Permutator (FP) Ciphers](https://eprint.iacr.org/2016/254)
A family of lightweight stream ciphers designed for resource-constrained environments:  


**Year**: 2015  
1. **FLIP**  
   - **Design Goal**: Configurable key lengths and efficient hardware/software implementations.  
   - **Security**: Enhanced resistance to linear and differential cryptanalysis via confusion and diffusion mechanisms.  

2. **FiLIP**  
   - **Improvements**: Adds nonlinear feedback mechanisms to FLIP for stronger security.  
   - **Application**: Optimized for better security without decreasing the FHE performance (see [Improved Filter Permutators for Efficient FHE: Better Instances and Implementations](https://doi.org/10.1007/978-3-030-35423-7_4)).  

3. **Elisabeth & Elisabeth-b**  
   - **Focus**: Higher throughput for FHE evaluation using ring F<sub>2^n</sub> (see [Towards Case-Optimized Hybrid Homomorphic Encryption](https://doi.org/10.1007/978-3-031-22969-5_2)).  
   - **Elisabeth-b**: New version for algebraic resistance (see [The Patching Landscape of Elisabeth-4 and the Mixed Filter Permutator Paradigm](https://eprint.iacr.org/2023/1895)).  

4. **Margrethe**  
   - **Enhanced Security**: Designed with the approach of Mixed Group F<sub>2</sub> and Z<sub>16</sub>.  
   - **Features**: Improved implementation using CGGI-based methods, E.g., CMUX tree LUT (referenced in [Secure and efficient transciphering for FHE-based MPC](https://eprint.iacr.org/2024/1702)).  

---

### Block Ciphers  
#### [LowMC](https://eprint.iacr.org/2016/687)  
**Designers**: Martin Albrecht et al.  
**Year**: 2015  
**Key Features**:  
- Optimized for **fully homomorphic encryption (FHE)** with minimal multiplicative complexity.  
- **Low algebraic degree** reduces computational overhead in FHE schemes.  
- **Security**: Resists algebraic and differential attacks (see [Improved Attacks on LowMC with Algebraic Techniques](https://eprint.iacr.org/2023/1718)).  

####  Rasta Family  
A series of ciphers minimizing nonlinearity operations for efficiency:  
- **Rasta**: Uses random permutations to reduce multiplicative complexity.  
- **AgRasta**: A variant of Rasta optimized for circuit depth which has been broken.  
- **Reference**: [Rasta: A cipher with low ANDdepth and few ANDs per bit](https://eprint.iacr.org/2018/181).  

####  FRAST  
**Design Goals**:  
- Combines Rasta’s low multiplicative complexity with LowMC’s FHE-friendly structure.  
- **Use Case**: Privacy-preserving computations and secure multi-party computation (MPC).  
- **Paper**: [FRAST: TFHE-friendly Cipher Based on Random S-boxes](https://eprint.iacr.org/2024/745).  

####  Transistor  
**Key Features**:  
- Tailored for **higher throughput and lower latency** with stream cipher work mode and AES-like structure.  
- **Paper**: [Transistor: a TFHE-friendly Stream Cipher](https://eprint.iacr.org/2025/282)

---

### F<sub>p</sub> Ciphers (Finite-Field Ciphers)  
####  Masta  
**Design**:  
- Operates over large prime fields (F<sub>p</sub>) to achieve **higher throughput and numeric data compatibility**.   
- **Paper**: [Masta: An HE-Friendly Cipher Using Modular Arithmetic](https://doi.org/10.1109/ACCESS.2020.3033564).  

####  Pasta  
**Applications**:  
- Optimized for **F<sub>p</sub> operation aided FHE scheme** (e.g., BGV/FV and CKKS).  
- Minimizes computational overhead in finite-field arithmetic.  
- **Reference**: [Pasta: A Case for Hybrid Homomorphic Encryption](https://eprint.iacr.org/2021/731).  

#### HERA  
**Design Philosophy**:  
- Hybrid approach combining integer FHE (BFV) and real number FHE (CKKS).  
- **Security**: The security claim of 192-bit was broken (as referred in [Algebraic Attack on FHE-Friendly Cipher HERA Using Multiple Collisions.](https://philosophymindscience.org/index.php/ToSC/article/view/11407)).  
- **Paper**: [Transciphering Framework for Approximate Homomorphic Encryption ](https://eprint.iacr.org/2020/1335).  

####  Rubato  
**Innovations**:  
- **Dynamic key-scheduling algorithm** to enhance resistance to correlation attacks.  
- **Algebraic resistance**: Adding noisy at the end of the update function. Only suit for CKKS transciphering.
- **Security**: Z<sub>2^n</sub> version of non-prime plaintext space was broken (as referred in [Cryptanalysis of Symmetric Primitives over Rings and a Key Recovery Attack on Rubato](https://eprint.iacr.org/2023/822))
- **Reference**: [Rubato: Noisy Ciphers for Approximate Homomorphic Encryption](https://eprint.iacr.org/2022/537).  

