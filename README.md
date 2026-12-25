# GitHub Slideshow — Git and GitHub Learning Lab

**Project description:** A legacy educational slideshow project built with Jekyll, GitHub Pages, Markdown and reveal.js, originally created for the GitHub Learning Lab course.

Welcome to **your** repository for your GitHub Learning Lab course. This repository will be used during the different activities that I will be guiding you through. See a word you don't understand? We've included an emoji 📖 next to some key terms. Click on it to see its definition.

Oh! I haven't introduced myself...

I'm the GitHub Learning Lab bot and I'm here to help guide you in your journey to learn and master the various topics covered in this course. I will be using Issue and Pull Request comments to communicate with you. In fact, I already added an issue for you to check out.

![issue tab](https://lab.github.com/public/images/issue_tab.png)

I'll meet you over there, can't wait to get started!

This course is using the :sparkles: open source project [reveal.js](https://github.com/hakimel/reveal.js/). In some cases we’ve made changes to the history so it would behave during class, so head to the original project repo to learn more about the cool people behind this project.

## Run locally

This is a legacy course repository, not an actively maintained production website. The reveal.js assets are vendored in the repository; keep the original license and attribution. To build using the Ruby/GitHub Pages toolchain compatible with `Gemfile.lock`:

```bash
bundle install
bundle exec jekyll serve
```

Visit the local URL printed by Jekyll. To run the project build/link checks, use `sh script/cibuild`. GitHub Pages publishing is a separate repository setting.

The repository review checked the first-party templates and referenced reveal.js paths; a complete Jekyll build could not be verified without the Ruby/Bundler environment. Legacy dependencies are retained to preserve the training exercise.
