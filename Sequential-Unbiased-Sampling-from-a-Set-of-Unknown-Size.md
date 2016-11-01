Implementing big data analysis techniques makes high demands on effective computer memory management. In many cases it is possible to perform effective training, using a smaller part of the training data samples. This allows significantly to reduce memory-- and processing time consumption. 

### Naive sampling
In order to select an unbiased (representative) subset **A** of samples from a large set **S** of all training data, one may use the algorithm:

```{r, eval = FALSE}
while samples s
    insert s into S
S <- shuffle(S)
for i <- 0 to |A| - 1 
    A[i] <- S[i]
```

This algorithm guarantiees that each element **s** from set **S** has probability **p = |A| / |S|** to be selected to the subset **A**. 

### Sequential sampling
The algorithm above implies simultaneous storage in memory **|A| + |S|** elements. For sake of reducing the memory consumption we propose an approximate _sequential_ sampling algorithm, which needs to keep in memory only **|A|** elements:

```{r, eval = FALSE}
i <- 0
while samples s
    if i < |A|
        A[i] <- s
    else
        if rand(0, i) < |A|
            k <- rand(0, |A| - 1)
            A[k] <- s
   i <- i + 1
```

here function **rand(a, b)** returns a random integer number from the closed interval **[a; b]**. Since usually **|A| << |S|**, the proposed sampling algorim allows for significant memory saving.