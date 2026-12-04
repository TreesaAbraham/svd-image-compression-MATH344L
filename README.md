# How Much of a Photo Can You Throw Away?
![Original photo and three compressed versions](figures/hero.png)

**We found out that a 512 x 512 photo can be stored about 13 times smaller with about 10.1% error, while tilting a striped image by 5 degrees makes it 69 times harder to compress.**
## The question
We wanted to use linear algebra methods and Python to practice compressing images. We also wanted to determine the best rank for image approximation that had a low error but also the greatest compression. Greyscale images are matrices of numbers, so SVD provides a way to analyze the tradeoff between storage and quality.
## The idea
A grayscale image is a matrix of brightness values. The singular
value decomposition (SVD) writes any matrix as a sum of simple
rank-one pieces, ordered from most to least important:
$$A = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T + \cdots$$
Keeping only the first k pieces needs k(m + n + 1) numbers
instead of mn. The Eckart-Young Theorem says no other choice of
k pieces gives a smaller error.
## Results
1. **Storage vs. quality:** For the camera image, the smallest rank to get a relative error under 10% is rank k=21. This meant that the compression ratio was 12.18, meaning that there were 12.18x fewer stored numbers. Rank k=20 results in 10.1% error, which misses the 10% threshold. Rank k=20 stores 12.8x fewer numbers, which corresponds to the about 13 times smaller claim in the hero figure. 
![Error vs. compression](figures/error_vs_ratio.png)
2. **Which images the SVD likes.** Horizontal stripes need only k = 1 for 5% error, but tilting the same stripes by just 5 degrees needs k = 69. The checkerboard needs k = 2 while the disk needs k = 26 (13x more), because the SVD works best on patterns lined up with the rows and columns.
![Same stripes, different angles](figures/angles.png)
## Limitations
- Error doesn't always match how the compressed image looks. Even though both our camera photo and text photo used k=5, the text image looks significantly different from the original photo.
- We counted stored numbers instead of bytes. Pixels are 1-byte integers, but SVD factors are 8-byte decimals. The real savings are smaller than our ratios. For example, at k=21, 12.18x fewer numbers results in a saving of only 1.5x bytes. 
- We only tested using greyscale photos. SVD compression will be different using colored photos.
## How to run it
Open any notebook in `notebooks/`, click "Open in Colab", then
Runtime -> Run all. Our functions are in `src/compress.py`.
## Data and references
- Test images: scikit-image (`skimage.data`), BSD license.
- `data/my_photo.png`: taken by us.
- C. Eckart and G. Young (1936), The approximation of one matrix
by another of lower rank, Psychometrika 1, 211-218.
## Use of AI tools
AI tools including Claude Opus 5.5 and Gemini within Google Colab were used to debug code, check the repo against the Milestone checklist, and edit comments.  
## About
Treesa Abraham, Minna Azeem, Arnav Mehta, Catherine Phillips, Ali Wallam, MATH 344L, University of South Carolina, Fall 2026.
