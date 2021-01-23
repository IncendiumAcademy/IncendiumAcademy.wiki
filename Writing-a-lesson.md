Be sure to read the terms in the [[Introduction]] first!

# Writing Markdown

First, learn some basic Markdown syntax [here](https://www.markdownguide.org/basic-syntax/). You'll likely find it familiar since it's so commonly used.

## Markdown editors

Jekyll supports some extra features like embedding LaTeX with `$ latex here $`, embedded HTML, and YAML front matter. 

I hightly recommend downloading [Typora](https://typora.io/) to edit your Markdown pages in, as it supports all of these features and previews everything live in a very user friendly way. There are many other Markdown editors out there, but for simplicity, please try this one first.

# What is this YAML thing?

YAML is another language for defining values. We can then read these values when generating the site to set things like the page name.

We add these values at the top of the page, between two lines as follows:

```yaml
---
YAML: goes here
---

Markdown goes here.
```

## Values you may set

Below you'll find a list of all the values you can set. Ignore anything afte `#`s, those are comments:

```yaml
layout: lesson # This tells us you're writing a lesson. DO NOT change this.
title: Your page title here
video: Youtube video URL here # If you want a big, front and center video for the page (similar to Khan Academy) add this tag.
nav_order: 1 # If you have multiple pages in a lesson, order them by number here
```

The way our current theme orders pages is a little confusing, so we're going to try to simplify it and explain it here later.

# Embedding things

## Images

Custom Images are a bit more complicated to add, since they should be hosted on GitHub as well, (if you just use a link, it could be deleted at any point). We'll figure something out for this at a later point.

## UI Components

We'll eventually create some of our own components (like an embedded YouTube video), though you can already use components like buttons and labels from the theme we're using [here](https://pmarsceill.github.io/just-the-docs/docs/ui-components).
