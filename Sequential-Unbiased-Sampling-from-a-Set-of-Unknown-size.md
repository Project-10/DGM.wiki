```{r, eval = FALSE}
i <- 0
while samples do
    if i < acc.size()
        acc[i] <- sample
    else
        if rand(0, i) < acc.size()
            k <- rand(0, acc.size() - 1)
            acc[k] <- sample
   i <- i + 1
```