*submitted by [Tom Westlake](https://github.com/tomwestlake121)*

The Datasaurus Dozen is a playful twist on Anscombe's Quartet.  A group of twelve datasets, with nigh-identical summary statistics, yet when plotted on a graph they prove to be distinctly dissimilar.

The animation below, utilising the `datasauRus`, `ggplot2` and `gganimate` packages, highlights the dangers of relying solely on summary statistics without considering the whole distribution

## The Code
```r
library(datasauRus)
library(ggplot2)
library(gganimate)

ggplot(datasaurus_dozen, aes(x=x, y=y))+
  geom_point()+
  theme_minimal() +
  transition_states(dataset, 3, 1) + 
  ease_aes('cubic-in-out')
```
![datasaurus](https://user-images.githubusercontent.com/28370599/44246283-4276fb80-a1d5-11e8-9a91-881b78f3884b.gif)

## Source
[Reanimating the Datasaurus](https://r-mageddon.netlify.com/post/reanimating-the-datasaurus/)