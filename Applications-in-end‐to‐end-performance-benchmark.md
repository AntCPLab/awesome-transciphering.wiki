# Allelic chi-square test. 

We perform Pearson’s chi-square test for independence using the CKKS scheme on the transciphered result. 
The task involves calculating the sum of squared differences between observed and expected frequencies. 
The input consists of data from 200 individuals, each containing 16,384 Single-Nucleotide Polymorphisms (SNPs), with each SNP represented as {0, 1, 2} using 2 bits of information. 
The total size of the plaintext data is approximately 800 KB.

# Privacy-preserving CNN inference. 

We evaluate the performance of CNN inference for the ResNet20 model using the CKKS scheme on the transciphered CIFAR-10 dataset. 
CNNs involve complex computations with numerous linear convolution layers, as well as non-linear ReLU layers, which are approximated by high-degree polynomials. 
The input data consists of images with dimensions 32 × 32 × 3, represented as 32-bit floating-point values, amounting to 12 KB per image. 
We implemented the CNN inference algorithm from [LLL+] in Lattigo.