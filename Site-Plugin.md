# Remember, remember, the Site of Mavenember

Remember the Maven site plugin? The one that used to look like [this](https://whatiscomingtomyhead.files.wordpress.com/2011/06/mavensite.png) but now looks nice like [this](https://maven.apache.org/plugins/maven-site-plugin/)?

Yeah I do too, and I miss it. Gradle really doesn't provide anything like this. Good news! There are so many people that attempted it. Bad news! Most of them failed attempts and are dead and abandoned. 

So I took a stab at it and borrowed from some of the half working projects and heavily from maven, bootstrap, the work of others, bookies, loan sharks, thieves and the Elders of Canterbury, simplifying things where ever possible. 

# Design

The Site Plugin (and sorry for stealing, I mean borrowing, err.. leveraging the name) uses a basic template file to produce the majority of the content. The template is then populated by a number of environment variables, the gradle.properties file, the dynamic menu generation, and finally, the content.

The content comes from internally generated content that is generally useful to developers (all the good old Project Information stuff that Maven's plugin does), and from the stuff you provide in the form of Markdown or Asciidoc. 

## Notes of a madman

If you're really bored, continue to the next section. This bit is all about what I found difficult with this task. 

Task order is a challenge - figuring out in what order to scan for stuff, generate content and populate content was tricky to get right. I finally ended up with a working solution that performs the following

1. Copy and record the Javadocs - this part is tricky with build variants and product flavors
2. Copy and record the Reports - this part was super hard, but gradle is dumb
3. Copy user content and templates - just a copy task
4. Generate then Navigation Menu - builds the left hand side nav menu
5. Prepare Template - prepares the template with all environment variables replaced, including the menu
6. GenerateCannedContent - this builds all of the stuff maven usually does for you, in markdown
7. Convert Content - converts all markdown and ascii doc stuff into html and removes the sources from the build directory, using the template.

Regarding the dump part, gradle as 0 governance on build reports. As such, I had to write a lot of stupid fragile code that's plugin specific and java vs android specific, and android normal vs android with flavors/variants. The folder structures are inconsistent and there's no naming conventions for anything. I hate it.


# Using the Site Plugin

Note: as of 1.0.14 this isn't necessary. The site plugin will auto download what you need. But if you're disconnected from the internet on the first run, it won't work.

1 .In the root of your project make the following directory structure

```
src
src/site
src/site/index.md
```


2 .Next you'll want to grab all the junk that's in Gradle-Fury's `src/site` folder. You really just need the `img`,`css`, and `js` folders.

3. Make a `index.md`

It is required! This is your splash page for your project. Make a good first impression!

## Adding custom content

Simply place any custom HTML or PDF docs in the `src/site` and they will be included in the site build and linked in the left hand side nav menu.

Gradle-Fury's site's plugin can also use Github styled Markdown and Asciidoc formatted docs. These docs are rendered down to HTML and injected into the same template as the rest of the site.

## Changing the site logo

Replace the `img/logo.png` with whatever you want.

## Customizing the site

Well, you have direct access to modify the template. Do whatever you want!

# What's missing?

 - Breadcrumbs
 - Per module site configurations (right now, it's just a composite for the whole project)
 - No deployment tasks

# What libraries are we using?

 - jQuery - https://jquery.com/
 - Twitter's Bootstrap - http://getbootstrap.com/2.3.2/
 - Bootstrap Sortable - https://github.com/drvic10k/bootstrap-sortable
 - Apache Fluido - original site
 - Based on Paul Speed @ filament https://sourceforge.net/p/filament/code/HEAD/tree/trunk/site/build.gradle

## Maven Site Plugin

Well it's not exactly the Maven Site Plugin, but it's our version of it. It's pretty darn close.
It uses theming inspired by [Apache Fluido](http://maven.apache.org/skins/maven-fluido-skin/) and is loosely based
on the work Paul Speed-2 @ filament did over [here](https://sourceforge.net/p/filament/code/HEAD/tree/trunk/site/build.gradle).

Instead of the APT based sites, we opted for a simpler solution, a singular page template 
which is then merged with generated content and your content using Markdown and the
[Common Mark](https://github.com/atlassian/commonmark-java) renderer. We also
looked at [Pegdown](https://github.com/sirthias/pegdown) but ran into performance issues.
[Asciidoc](https://github.com/asciidoctor/asciidoctorj)/docbook
 
### Make the site

Before making the site, you should run all your tests and any gradle tasks that generate reports.
If they were't created first, they won't be included with site generation.

Also before making, you need to make some directories and files.

```bash
mkdir src
mkdir src/site/
```

Next, you'll want to grab all the files from gradle-fury's [src/site/](https://github.com/chrisdoyle/gradle-fury/tree/develop/src/site).
Put those files in your `src/site/` folder.

Next, create or edit `index.md`. This will be come your site's `index.html`, the first page people will look at it. 

**Note:** if you're looking for gradle-fury's index.md page, you won't find it. Instead, we copy this readme.md to the right place 
and rename it.

Most Github flavored markdown tags are supported. You can also any files put in `src/site/` will
be included in the site. Any html or pdf files in the root `src/site/` will be auto-linked on the left hand site
navigation menu.

We also took some liberties from the maven-site-plugin. Many of the pages it generates can be reduced to just a link.
For instance, the location of the source (do we really need an entire web page that only shows the link to the source code?). 
Same goes for CI, distro management and issue tracking.

```bash
./gradlew install -Pprofile=javadoc,sources
# if needed, for distribution projects
./gradlew distZip -Pprofile=javadoc,sources
# if needed, for on device android test and reports
./gradlew cC
# if needed, for findbugs
./gradlew check
# if needed, for jacoco
./gradlew jacocoTestReport

# finally, generate the site
./gradlew site
```

The output goes to `rootDir/build/site/`

In the future, we may add some extra tasks for zipping up the site, deploying to an ftp or something else.

### What is generated by the site plugin?

Here's a quick list

 - Project Summary, all of the artifacts of your project, derived from the project itself and gradle.properties
 - Project Team, from gradle.properties
 - Links to the source, issue tracker, CI and distribution pages
 - All javadocs are included and linked
 - Project repository list, from gradle.properties
 - Dependency report - for all the artifacts of your project, derived from the project itself
 - Project reports - for all artifacts of the project, any and all things from the build/reports folder is included and linked (see the quality plugin). Includes test reports, connectedCheck, Findbugs, PMD, etc
 - Converts and themes all your .md and .asciidoc files from the root/src/site and links them in