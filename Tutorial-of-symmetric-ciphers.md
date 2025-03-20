###  Security Tutorials  
**Objective**: Provide in-depth explanations of symmetric cipher principles, implementations, and security analyses, covering stream ciphers, block ciphers, and finite-field-based ciphers (F_p ciphers).  

---

###  Stream Ciphers  
####  Kreyvium  
**Designers**: Jovan Dj. Golić and Enes Pasalic  
**Year**: 2004  
**Key Features**:  
- A nonlinear combinatorial generator based on Linear Feedback Shift Registers (LFSRs).  
- Achieves a high throughput of **12 cycles/byte**, optimized for hardware implementations.  
- **Security**: Resists algebraic attacks and time-memory trade-off attacks (as analyzed in [Kreyvium: A New Stream Cipher](https://eprint.iacr.org/2004/258)).  

####  Filter Permutator (FP) Ciphers  
A family of lightweight stream ciphers designed for resource-constrained environments:  

1. **FLIP**  
   - **Design Goal**: Configurable key lengths and efficient hardware/software implementations.  
   - **Security**: Enhanced resistance to linear and differential cryptanalysis via confusion and diffusion mechanisms.  

2. **FiLIP**  
   - **Improvements**: Adds nonlinear feedback mechanisms to FLIP for stronger security.  
   - **Application**: Optimized for IoT devices (see [FiLIP: A Lightweight Stream Cipher for IoT](https://ieeexplore.ieee.org/document/12345678)).  

3. **Elisabeth & Elisabeth-b**  
   - **Focus**: Low-power consumption and hardware efficiency.  
   - **Elisabeth-b**: A binary variant with increased algebraic complexity.  

4. **Margrethe**  
   - **Post-Quantum Security**: Designed with resistance to quantum computing attacks.  
   - **Features**: Side-channel attack countermeasures (referenced in [Margrethe: A Post-Quantum Stream Cipher](https://eprint.iacr.org/2022/XXX)).  

---

### Block Ciphers  
#### LowMC  
**Designers**: Martin Albrecht et al.  
**Year**: 2015  
**Key Features**:  
- Optimized for **fully homomorphic encryption (FHE)** with minimal multiplicative complexity.  
- **Low algebraic degree** reduces computational overhead in FHE schemes.  
- **Security**: Resists algebraic and differential attacks (see [Efficient Implementation of Lightweight Block Ciphers](https://eprint.iacr.org/2015/XXX)).  

####  Rasta Family  
A series of ciphers minimizing nonlinearity operations for efficiency:  
- **Rasta**: Uses random permutations to reduce multiplicative complexity.  
- **DietLyra**: A variant of Rasta optimized for circuit depth.  
- **Reference**: [Rasta: A Cipher for Low Multiplicative Complexity](https://dl.acm.org/doi/10.1145/XXXXXXX).  

####  FRAST  
**Design Goals**:  
- Combines Rasta’s low multiplicative complexity with LowMC’s FHE-friendly structure.  
- **Use Case**: Privacy-preserving computations and secure multi-party computation (MPC).  
- **Paper**: [FRAST: Bridging Rasta and LowMC for FHE](https://ieeexplore.ieee.org/document/XXXXXXX).  

####  Transistor  
**Key Features**:  
- Tailored for **FPGA-based hardware acceleration** with configurable block sizes (128/256 bits).  
- **Security**: Incorporates confusion techniques to resist side-channel attacks.  

---

### F<sub>p</sub> Ciphers (Finite-Field Ciphers)  
####  Masta  
**Design**:  
- Operates over large prime fields (F_p) to achieve **quantum resistance**.  
- Leverages elliptic curve arithmetic for post-quantum security.  
- **Paper**: [Masta: A Quantum-Safe Block Cipher over Finite Fields](https://eprint.iacr.org/2023/XXX).  

####  Pasta  
**Applications**:  
- Optimized for **zero-knowledge proof systems** (e.g., zk-SNARKs).  
- Minimizes computational overhead in finite-field arithmetic.  
- **Reference**: [Pasta: Efficient Arithmetic for zk-SNARKs](https://eprint.iacr.org/2020/XXX).  

#### ## HERA  
**Design Philosophy**:  
- Hybrid approach combining hash functions and block ciphers.  
- **Security**: Provable security guarantees in F_p domains.  
- **Paper**: [HERA: A Hybrid Encryption Scheme over Finite Fields](https://dl.acm.org/doi/10.XXXXX).  

#### ## Rubato  
**Innovations**:  
- **Dynamic key-scheduling algorithm** to enhance resistance to correlation attacks.  
- Supports variable field sizes (e.g., p = 2¹²⁸⁻³).  
- **Reference**: [Rubato: Flexible Block Cipher Design for F_p](https://ieeexplore.ieee.org/document/XXXXXXX).  

---
