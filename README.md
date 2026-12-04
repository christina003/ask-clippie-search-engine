# AskClippie

A cloud-based web search engine, built as the final school team project for CIS 5550 at the University of Pennsylvania. It crawls the web, indexes and ranks the pages, and serves results through a browser frontend. It was deployed on Amazon EC2.

## Team

- Quiyet: https://github.com/quiyetbrul
- Jia-Jia: https://github.com/zhus-on-first
- Joanna: https://github.com/joannactw
- Christina: https://github.com/christina003

## Features

### Search suggestions

Completions appear under the search box as you type and update with each keystroke.

![Typing "aero" shows suggestions such as aerospace and aeronautics](docs/gifs/search-suggestions.gif)

### Infinite scrolling

More results load as you scroll down the page. A **Load more** button also appears in the demo.

![Scrolling through results for "aerospace" while more load](docs/gifs/infinite-scroll.gif)

### Cached pages

Each result has a **View Cached Page** link that opens the copy saved by the crawler, labeled with the original URL and crawl date.

![Opening and scrolling a cached copy of a result](docs/gifs/cached-page.gif)

### Spell suggestions

A query that looks mistyped gets a **Did you mean** link. In the demo, `skiresort` suggests `ski resort`.

![Searching "skiresort" and following the suggestion to "ski resort"](docs/gifs/spell-suggestion.gif)

### Also in the interface

- Result snippets with the query terms in bold
- A **Use my location** option next to the search box

## How it works

A crawler collects web pages, batch jobs build the index and PageRank scores, and a search frontend ranks and displays the results.

## Source code

This was a school project, so the source code is not included in this repository.
