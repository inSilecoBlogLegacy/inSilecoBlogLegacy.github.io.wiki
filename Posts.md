In this section we provide guidelines for people interested in writing a blog post.



### Subject matter

The blog is geared towards computational ecology at large. This means that it
can be directly related to computational ecology, but does not have to be
explicitly expanding on the subject. For example, it may also deal with ecology,
your experience as an ecologist and computational tools. It may include code,
but it may also be an opinion piece or even a short concise literature review on
a specific subject you may wish to expand on.

### How to create and add a new post

A new post is a Markdown or an R Markdown file added in the `content/post` folder.
Importantly enough, `blogdown` offer two main ways to render R Markdown files (see 
https://bookdown.org/yihui/blogdown/output-format.html). Post can use any of them, but currently 
the syntax highlighting is much nicer with chroma (set in `static/css/syntax.css`), and thus, unless 
specific features not supported by Goldmark are required, `.Rmarkdown` and `.markdown` file 
extensions are preferred.
There are no limitation in terms of number of character per post. We should
however be aware that readers rarely (if ever) spend hours reading the same
post. The table of content is generated using `tocify` and only records title of
level 2 and 3. Level 1 should be used **only** for the title of the posts.

The author of the post must take advantage of the `yaml` front matter to edit
the meta-data associated with his post. Below is a description of the different
fields to be used.

- **author**: who wrote the post (may be a list of co-authors);
- **date**: when the post was written (YYYY-MM-DD format);
- **draft**: if `true` the post will not be made `public`, *i.e.* not available on the online version of the website; the post will however be rendered locally
and a badge "underDevelopment" will be added;
- **edits**: a list of maps of two elements: *date* and *comment* that are used to describe edits on the post;
- **estime**: estimate of the reading time;
- **layout**: which layout must be used; note the default layout is the one required for
posts;
- **license**: by default, content is licensed under CC-BY-4.0, if you need another licence, please specify its name in the sub-field `name` and a link to the description of the license under the `url` sub-field. If you are fine with CC-BY-4.0, do not add this field!
- **output**: rmarkdown options;
- **review**: if `true` a badge will be added to indicate that the post is under review. Posts may also be public (author's choice);
- **reviewer**: reviewer(s) of the post;
- **tags**: keywords used to index posts;
- **title**: title of the blog post;
- **rbloggers**: if `true` then the post will be added to our `r-bloggers/index.xml` rss flux, shared on r-bloggers and a badge will be added;
- **tweet**: text associated with the tweet button.

Given the kind of posts found of the blog (that could be tricky), the estimated
time to read the post (`estime`) should better be estimated roughly by
ourselves. 300 words read per minute for a post that is reasonably tricky. Also,
the author(s) of the post should take the time to read the code, figures, etc.
Finally, the author should do his best to select the tags, so the reader easily
access posts with similar content.


### Writing guidelines


### Adding build environment information

In order to make your post as reproducible as possible, it is crucial to add information pertaining to the build envireonnement. In other words, the author of the post is responsible for providing all the relevant information about the computational tools that were used to run the code details in the blog post.

When writing a post about R, we strongly encourage to copy paste the code below at the end of the post.

```html
<br><br>
<details>
<summary>
  <h4>
    <i class="fa fa-cogs" aria-hidden="true"></i> Session info
    <i class="fa fa-chevron-down" aria-hidden="true"></i>
  </h4>
</summary>

<!-- uncomment below in your post  -->
<!-- ```{R sessionInfo}
sessionInfo()
``` -->
</details>
```

This is actually mandatory for posts that are archived and thus no longer build
by Travis CI.



### Figures

#### Format 

Figure can use any format (see https://bookdown.org/yihui/rmarkdown-cookbook/graphical-device.html)
PNG and SVG are however preferred. For SVG `dev:svg` must be avoided and `dev:svglite` should 
be used insteade (see https://stackoverflow.com/questions/50767445/how-to-fix-failed-to-load-cairo-dll-in-r).


### Citations and reference list

A common reference management system has been set up for the blog. We are
working from a common `.bib` file: `~/data/bib/inSilecoRef.bib`. Updating this
file with new references is done by adding DOIs to the file
`~/data/bib/listDOI.csv` and adding this code to the main body of posts
that need a bibliography:

```{r bibSetUp, echo=FALSE}
source('../../static/Rscript/bibSetUp.R')
```

Note that the path needs to be adjusted depending on the path of the post.
Link to the bibliography and the citation style is then added to the yaml
header of the posts:

```yaml
bibliography: [../../data/bib/inSilecoRef.bib]
csl: [../../data/bib/nature.csl]
link-citations: yes
```

In-text citations are added to posts using [common markdown citation
procedures](https://rmarkdown.rstudio.com/authoring_bibliographies_and_citations.html)
and the bibliography is added by finishing the post with the header `##
References`.

Also, when you need to add a link to an R package, you may find these three
functions from helpful: `url_cran()`, `url_bioc()` and `url_gh()`. They are
available in our [inSilecoRef](https://github.com/inSileco/inSilecoRef) package
that is loaded by in `codeChunkSetUp.R` that should be loaded at the beginning
of every post. Then, any of these functions can be used in [inline
code](https://rmarkdown.rstudio.com/lesson-4.html). For instance,  `` `r
url_cran("ps")` `` will add the link to the CRAN for the package `ps`.



### Archiving a posts

There are posts that are heavy, either because of the computational resources it takes to be generated (e.g. benchmarks, data retrieval) or because of its dependency tree. After a while it may be better to avoid re-building such posts. In this case, the post should be archived, which simply means the post is no longer rebuilt on deployment and therefore the code is no longer been checked for newer released of packages.

The process to archive a post is as follows:

1. the post is rebuilt one more time with `.Rmarkdown` as file extension rather than `.Rmd` so that a `.markdown` file is generated ([see this explanation for further details](https://bookdown.org/yihui/blogdown/output-format.html));

2. the `.Rmarkdown` should be moved to `static/oldsouce` and the extension should
be switched to `.Rmarkdown.origin` to avoid `blogdown` attempts to build the post;

3. the YAML header of the `.markdown` should include `archived: YYYY-MM-DD` so that a badge could be added to indicate when the post was archived. Note that as we add a `sessionInfo()` at the end of all posts, the reader will always be able to check the versions of R and packages that were used to generate the post.
