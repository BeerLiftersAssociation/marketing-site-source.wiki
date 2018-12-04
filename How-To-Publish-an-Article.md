## Preface
### Purpose
* How to publish your first article
### Requirements: 
* Basic working knowledge of git, markdown
### Recommendations
* Light understanding of static web pages, "Github Pages", web development
### Access/Tools needed
* _Tool_ Local git client, local text editor.  Advanced combinations of these like [Atom](https://atom.io/) or Pycharm would work fine.  Typically most mature IDEs have local plugin support for a markdown renderer.
* _Access_ Commit rights to [Build Output](https://github.com/BeerLiftersAssociation/beerliftersassociation.github.io) and [Source](https://github.com/BeerLiftersAssociation/marketing-site-source).

## Process
### High Level
1. Check out source repo
2. Copy template, edit page
3. Use build script for streamlined check-ins and publish

### Step-by-step
#### Move to working directory

#### Clone repos
````  
git clone git@github.com:BeerLiftersAssociation/marketing-site-source.git
git clone git@github.com:BeerLiftersAssociation/beerliftersassociation.github.io.git
````

#### Prepare article template
````
cd marketing-site-source
cp _template/
cp .\_template\1970-01-01-article-template.md _posts/
cd _posts/
# Here we are writing an article titled "Project-One-Product-Design" on 2018-12-04
# Use your own applicable values.  Follow convention of using hyphen char for spaces.
mv .\1970-01-01-article-template.md .\2018-12-04-Project-One-Product-Design.md
````

#### Open this new file in your editor



