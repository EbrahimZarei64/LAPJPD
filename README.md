A Secure and Fast Medical Image Encryption Scheme by Locality-aware Parallel Joint Permutation and Diffusion for IoMT

In the Internet of medical things (IoMT), the data is sent over an unsecure network. Thus, it
is necessary to ensure security of the data through cryptographic algorithms. In addition, the
real-time requirement in IoMT and its future landscape necessitate efficiency of the algorithm.
The present study proposes a cryptographic algorithm with the emphasis on efficiency in terms
of execution time. The proposed algorithm performs permutation and diffusion steps jointly to
enhance both security and performance. In addition, it is designed so that it exposes a high
degree of parallelism to be exploited by today parallel CPUs. Further, as images are bulk, any
computation on them is data-intensive and enhancing image encryption speed also requires
to leverage data locality. Thus, locality-awareness is considered in the design of the proposed
algorithm. The evaluation results show that our algorithm provides high security and robustness
against different attacks. Moreover, it obtains significantly lower execution times with respect to
several existing methods, which makes it suitable for IoMT systems. For a medical image of size
2048 × 2048, our method only takes around 120 milliseconds for encryption on a Raspberry Pi 5.
