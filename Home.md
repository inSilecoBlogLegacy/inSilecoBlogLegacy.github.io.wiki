
Welcome to the inSileco.github.io wiki!
In this section we explain how to run the blog locally.

## Getting started

### Install blogdown and the blog

This blog is created with [blogdown](https://bookdown.org/yihui/blogdown/) that basically use [Hugo](https://gohugo.io/) and [Rmarkdown](https://rmarkdown.rstudio.com/) to generate a blog. The first step in to install the R package `blogdown`


```r
if(!require(devtools)) install.packages('devtools')
devtools::install_github('rstudio/blogdown')
```

Then, if you have never used Hugo before, you can install it
directly from R:

```r
blogdown::install_hugo()
```

Finally, in order to install our blog, clone the GitHub repository:

```
git clone https://github.com/inSileco/inSileco.github.io.git
```

### Deploy the server

1. Set the repository you clones as your working directory

2. Check that you are at the `HEAD` of the `dev` branch and in the inSileco.github.io folder (otherwise you should
switch branch and/or pull).

2. Then, run: `blogdown::serve_site()`, if you are using a bash terminal, you
may run `Rscript -e 'blogdown::serve_site()'`

3. Site is available at `http://127.0.0.1:4321` from your browser.



## Workflow


If any changes are made on one of the source files, the site will be auto-generated and changes will be displayed at the `localhost` address (`http://127.0.0.1:4321`).
