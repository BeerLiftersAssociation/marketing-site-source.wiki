## Preface
### Purpose
* How to publish your first article
### Difficulty Level
* Low - Medium, Outside of writing content about 15m to do first time.
### Requirements: 
* Basic working knowledge of git, markdown
* Git env setup with key (see Access below).  You be able to push commits.
### Recommendations
* Light understanding of static web pages, "Github Pages", web development
### Access/Tools needed
* _Tool_ [Jekyll installed](https://jekyllrb.com/docs/installation/)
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
The file is broken into two sections, "front-matter" and content body
##### Edit the front matter
* Cover: this is a photo currently stored in repo-root>assets>images>posts/.  Eventually we'll host out of S3.
  * You can use the default test-bars.png until a better image is found
  * I typically like [unsplash](https://unsplash.com/).  Please embed the credit badge at the bottom of the page, it is a copy-able code block at the bottom of the unsplash page ("Copy" button) when you use the green download button.
    * Photo-processing.  I usually open the high-res photo in gimp and resize the image to 1024xblah (wide ratio is better on our site).  I can help with this if you don't want to mess around.
* Title: Set the title you used in the file name, ie Project One Product Design.  No hyphens needed here for spaces
* Date: Set the date you used in the file name, ie 2018-12-04 07:00:01
* Tags: Set the tags you'd like
  * Matching value has to exist in <repo-root>/_data/tags.yml.  You can add if you think it is good and will have reuse.
  * Separate values by , character.  Important: much site logic uses the **first** tag for stuff, so consider that the key tag and any additional as nice-to-have metadata for filtering.
* Author: Your name here.  Has to match an existing value in <repo-root>/_data/authors.yml, "username" value.

##### Edit content body
Using markdown here, write your content.
See <repo-root>/_template/2018-11-22-new-author-test-template.md for a comprehensive styling guide provided by the Ghost team.

#### When ready to publish
* See <repo-root>/deploy.sh.  It has steps and can be run as is.
* Slack integration will announce when a push happens to github pages repo, and when it "deploys".  Refresh a couple times in your web browser after that to clear cache, and you should see your post at the top.  https://beerliftersassociation.github.io/  
  * Note we can only deploy 10x/hour (github pages api limit)

## Notes
[Jekyll Docs, Posts](https://jekyllrb.com/docs/posts/)
