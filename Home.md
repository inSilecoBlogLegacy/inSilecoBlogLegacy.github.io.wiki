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


1. Make sure your at the `HEAD` of the `dev` branch and in the inSileco.github.io folder;

2. Create a new branch (choose a name that reflects what you are adding, here
I chose `sppost`) `git branch sppost`;

3. Switch branch: `git checkout sppost`; Note that you can create and switch branch
with a single line of command `git checkout -b sppost`

4. Run the server locally (see above);

5. Do your changes:
    - to create a new empty post with `Rscript -e 'blogdown::new_post('MY_TITLE')'`
    in your terminal, or `blogdown::new_post('MY_TITLE')` after opening R (again the
    working directory must be the root of this repo); alternatively, use do `hugo new post/yourpost.Rmd` which will use the [archetype](https://gohugo.io/content-management/archetypes/) `post.Rmd`;
    - check the writting guidelines in the [[Contributing]] section;
    - if any changes are made on one of the source files, the site will be
    auto-generated and changes will be displayed at the `localhost` address
    (`http://127.0.0.1:4321`), so you can locally visualize the final rendering.

4. Once you are done with your changes, commit and push your changes (you will
  have to push your branch on the Github repository).

5. Open a [Pull Request (PR)](https://help.github.com/articles/about-pull-requests/)

6. Assign your PR to a reviewer;

7. The reviewer (that might be yourself) will squash and merge the post **once the
build passed on Travis**.

8. Once the PR is merged, do not forget to pull the `dev` branch!
