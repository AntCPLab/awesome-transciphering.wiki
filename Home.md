This repository accompanies our paper [SoK: FHE-Friendly Symmetric Ciphers and Transciphering](https://arxiv.org/abs/2101.07078) and provides additional notes and remarks on the investigated tools.




# Transcipher compatibility 
![Transcipher framework](https://github.com/nc26676027/sok_fhe_friendly_symmetric_ciphers/blob/main/figure/HHE.jpg)


## Overview of Transciphering Compatibility

| Transciphering Method | Message Format | FHE-friendly Z<sub>2</sub> Ciphers | AES  | F<sub>p</sub> Ciphers |
|-----------------------|----------------|------------------------------------|------|-----------------------|
| CGGI-based            | Binary         | ●                                  | ◐   |     ○                  |
| RtF                   | Numeric        | ○                                  | ○    | ●                     |
| BtR                   | Binary         | ○                                  | ●    | ○                     |

### Legend
- `○`, `◐`, and `●` denote the compatibility level of the ciphers for each transciphering method, ranging from least compatible to compatible (`○`< `◐` < `●` ).



# Performance tutorials


## Transcipher benchmarks 
<!-- README version: ![Table of FHE libraries](docs/tableI.png) -->
<!-- Wiki version:-->
![Table of throughput and latency benchmark](https://github.com/nc26676027/sok_fhe_friendly_symmetric_ciphers/blob/main/figure/Throughput_latency_benchmark.png)

![Figure of throughput and latency benchmark](https://github.com/nc26676027/sok_fhe_friendly_symmetric_ciphers/blob/main/figure/benchmark_latency_throughput.png)

## Application benchmarks
<!-- README version: ![Table of FHE compilers](docs/tableII.png) -->
<!-- Wiki version:-->
![Table of end-to-end application comparison](https://github.com/nc26676027/sok_fhe_friendly_symmetric_ciphers/blob/main/figure/Application_benchmark.png)

## Client side efficiency
![Table of client side benchmark](https://github.com/nc26676027/sok_fhe_friendly_symmetric_ciphers/blob/main/figure/Client_side_comparison.png)


# Tools
## Libraries
| Library   | Code | Docs| License |
|-----------|------|----|-----|
| concrete  | [GitHub](https://github.com/zama-ai/concrete)               | https://concrete.zama.ai/                                                                                      | AGPL-3.0     |
| lattigo   | [GitHub](https://github.com/ldsec/lattigo)                  | --                                                                                                             | Apache-2.0   |
| TFHE      | [GitHub](https://github.com/tfhe/tfhe)                      | https://tfhe.github.io/tfhe/                                                                                   | Apache-2.0   |

