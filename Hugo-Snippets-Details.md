## Purpose
The idea behind the theme is to use taxonomies, and the corresponding taxonomy and terms pages, to build longer posts in a modular way. For example, multiple code snippets of the same programming language will appear as a long post on the term page, separate by a line, instead of appearing as different posts (see image below).

<p align="center">
  <img width=162px
src="https://github.com/JensAdamczak/hugo-snippets/blob/master/images/hugo_snippets_list_page.png"
alt="Snippets Term Page" />
</p>


## Configuration
The [configuration file](https://github.com/JensAdamczak/hugo-snippets/blob/example-site/config.yml) illustrates how to use the theme.

```
taxonomies:
  article: articles
  link: links 
  snippet: snippets
menu:
  main:
    - identifier: "About"
      name: "About"
      url: "/about/"
    - identifier: "archive"
      name: "Archive"
      url: "/archive/"
```

To replicate the structure of the example site, only the taxonomies and menu need to be specified.

## Branches
The repository contains three branches with distinct purposes. 

### master
The master branch contains the source code of the theme. The theme can be used to build a Hugo website, e.g. by adding it as a submodule to your own project (see [Step 3: Add a Theme](https://gohugo.io/getting-started/quick-start/#step-3-add-a-theme) of the *Quick Start* section on the Hugo website).

### example-site
The example-site branch illustrates how to use the theme, i.e. it contains the appropriate config.yml and content folder structure to use the theme as intended. The website can be published with the [publish.sh](https://github.com/JensAdamczak/hugo-snippets/blob/example-site/publish.sh) script. The website that will be built is stored in the public folder and the gh-pages branch.

### gh-pages
The gh-pages branch contains the code of the built site. This branch has been introduced to keep the code of the site separate from the source code of the example-site that was used to generate it. The setup follows the instructions on the [Hosting and Deployment](https://gohugo.io/hosting-and-deployment/hosting-on-github/#preparations-for-gh-pages-branch) part of the Hugo website and you can check there for more details. 

Note that the gh-pages branch is set up as a work tree in the public folder of the example-site branch, i.e. the branch will switch when changing folders.