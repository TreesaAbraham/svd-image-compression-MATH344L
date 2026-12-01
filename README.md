# How Much of a Photo Can You Throw Away?
![Original photo and three compressed versions](figures/hero.png)
**[Your main finding, with numbers. Example: A 512 x 512 photo can
be stored 13 times smaller with only 10% error, but tilting a
striped image by 5 degrees makes it 70 times harder to compress.]**
## The question
[Two or three sentences: what you wanted to find out, and why.]
## The idea

3

A grayscale image is a matrix of brightness values. The singular
value decomposition (SVD) writes any matrix as a sum of simple
rank-one pieces, ordered from most to least important:
$$A = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T + \cdots$$
Keeping only the first k pieces needs k(m + n + 1) numbers
instead of mn. The Eckart-Young theorem says no other choice of
k pieces gives a smaller error.
## Results
1. **[Storage vs. quality.]** [One sentence with numbers.]
![Error vs. compression](figures/error_vs_ratio.png)
2. **[Which images the SVD likes.]** [Your Milestone 4 finding.]
![Same stripes, different angles](figures/angles.png)
## Limitations
- [Example: our error measure does not always match what people
see: the text image had a small error but was unreadable.]
## How to run it
Open any notebook in `notebooks/`, click "Open in Colab", then
Runtime -> Run all. Our functions are in `src/compress.py`.
## Data and references
- Test images: scikit-image (`skimage.data`), BSD license.
- `data/my_photo.png`: taken by us.
- C. Eckart and G. Young (1936), The approximation of one matrix
by another of lower rank, Psychometrika 1, 211-218.
## Use of AI tools
[Honest and specific: which tools, for what.]
## About
[Names], MATH 344L, University of South Carolina, Fall 2026.
