# How Much of a Photo Can You Throw Away?
![Original photo and three compressed versions](figures/hero.png)

# We found out that a 512 x 512 photo can be stored 13 times smaller with about 10.1% error, tilting the striped image by 5 degrees makes it 69 times harder to compress.
## The question
We wanted to use linear algebra methods and Pyhon to practice compressing images. We wanted to determine the best rank for image approximation that had a low error but also the greatest compression. Greyscale matrices are a matrix of numbers, so SVD provides a way to analyze the tradeoff between storage and quality.
## The idea
A grayscale image is a matrix of brightness values. The singular
value decomposition (SVD) writes any matrix as a sum of simple
rank-one pieces, ordered from most to least important:
$$A = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T + \cdots$$
Keeping only the first k pieces needs k(m + n + 1) numbers
instead of mn. The Eckart-Young theorem says no other choice of
k pieces gives a smaller error.
## Results
1. **Storage vs. quality:** [One sentence with numbers.]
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
AI tools including Claude Opus 5.5 [whatever else you guys used] was used to debug code, checking the repo against the milestone checklist, and editing comments
## About
Treesa Abraham, Minna Azeem, Arnav Mehta, Catherine Phillips, Ali Wallam, MATH 344L, University of South Carolina, Fall 2026.
