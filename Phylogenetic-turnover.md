> [Click here for full working script](https://github.com/DomBennett/treeman/blob/master/other/3_turnover.R)

**Aim**: Measure phylogenetic turnover between communities

**Ingredients**
* Community absence/presence data
* Phylogenetic tree of community

**Problem**

In this case example, we're interested in understanding how biodiversity changes between ecological communities. Specifically how phylogenetic diversity changes. Previously, most who study this question only look at total branch length. However, branch identity is also important. The `TreeMan` object is ideally suited for determining which spans are present and absent between communities. It can be calculated using the `calcOvrlp()` function. Here we demonstrate how two communities that both share similar levels of phylogenetic diversity, show significant phylogenetic turnover -- a metric that would be difficult to calculate with alternative phylogenetic objects.

**Steps and Code**

First we need to load some functions required for this specific exercise, these are \code{genCommData()} and \code{plotCommData}. These functions are not part of the \code{treeman} package, and so we will need to source them from the internet.

```R
library(treeman)
# requires two functions from MoreTreeTools
source('https://raw.githubusercontent.com/DomBennett/treeman/master/other/mtt_community_tools.R')
```

Now with these functions, we can generate two dummy community presence datasets along with a phylogenetic tree. The strength of the phylogenetic signal is determined by the `dpsi` variable, the higher the variable the less likely species will be shared between communities. Here, we will use a relatively value of 5.

```R
ntips <- 500
tree <- ape::rtree(ntips)
dpsi <- 5  # power difference
psi_1 <- dpsi
psi_2 <- -dpsi
focal <- round(ntips*0.5)
mean.incid <- ntips*0.05
c1 <- genCommData(tree=tree, psi=psi_1,
                  mean.incid=mean.incid,
                  mean.abun=mean.incid,
                  nsites=1, focal=focal)
c2 <- genCommData(tree=tree, psi=psi_2,
                  mean.incid=mean.incid,
                  mean.abun=mean.incid,
                  nsites=1, focal=focal)
```

Using the `commplot()` will give us a feel for how strong the signal is. The different coloured dots represent the species in each of the communities. The two communites have relatively similar phylogenetic diversity values, but both are represented by different sets of species.

```R
cmatrix <- rbind(c1, c2)
cmatrix[cmatrix > 0] <- 1
commplot(cmatrix, tree, groups=c(1,2), no.margin=FALSE)
mtext(text=paste0('psi = ', dpsi))
```

Now for the permutation to test whether the turnover between the two communities is significantly different. To do this, we can randomly select the same number of species to generate a null community and compare what proportion of the branch lengths between the null community and one of the community's is shared using `calcOvrlp()`. We can repeat this process `iterations` times to generate a null distribution. Comparing the proportion of shared branches between the two communities to that in the null distribution will give us the level of significance. 

```R
tree_tm <- as(tree, 'TreeMan')
c1_ids <- colnames(c1)[c1[1, ] > 0]
c2_ids <- colnames(c2)[c2[1, ] > 0]
obs_ovrlp <- calcOvrlp(tree_tm, c1_ids, c2_ids)  # determine the proportion of shared branch length
iterations <- 99
null <- rep(NA, iterations)
for(i in 1:iterations) {
  cat('.... [', i, ']\n', sep='')
  null_tips <- sample(tree_tm['tips'], length(c1_ids))  # generate null distributions
  null[i] <- calcOvrlp(tree_tm, c1_ids, null_tips)
}
p_value <- sum(obs_ovrlp >= null)/iterations
hist(null, main="", xlab="", ylab="")
abline(v=obs_ovrlp, col="red")
mtext(paste0("P-value: ", signif(p_value, 3)))
cat("P-value: ", signif(p_value, 3), "\n", sep="")
```

With a `dpsi` of 5 we get very significant turnover between the two communities. Changing the `dpsi`, the size of the tree and even the shape of the tree (APE's `rtree()` creates a balanced tree) will produce different responses.

![Siginficant turnover](https://raw.githubusercontent.com/DomBennett/treeman/master/other/turnover.png)


**Next page: [Running in parallel](https://github.com/DomBennett/treeman/wiki/Running-in-parallel)**