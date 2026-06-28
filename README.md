# PageRank Web Crawler

This is my project from the Python for Everybody capstone course on Coursera (University of Michigan). The idea is to build a simplified version of how search engines rank pages - crawl some websites, look at how the pages link to each other, then run PageRank to figure out which pages are most "important" based on that link structure.

## What it actually does

1. Crawls a website starting from one URL, following links to other pages on the same site
2. Saves all the pages + their links into a SQLite database
3. Runs the PageRank algorithm on that data (basically the same math Google originally used)
4. Spits out a ranked list of pages
5. Turns the top 25 pages into an interactive graph you can view in a browser

## The graph

![Network graph](network_graph.png)

Bigger circles = higher PageRank score. You can see how some pages end up way more "connected" than others just based on how many other pages link to them.

## Terminal output

![PageRank terminal output](pagerank_output.png)

## Sites I crawled

- python-data.dr-chuck.net (the test site the course gives you)
- books.toscrape.com (a site made specifically for practicing web scraping, since it has no bot blocking)

## How to actually run this

python3 spider.py      # crawls the site, asks for a URL and how many pages
python3 sprank.py      # runs PageRank on whatever you crawled
python3 spdump.py      # shows you the ranked results in the terminal
python3 spjson.py      # builds the data for the graph

Then run python3 -m http.server 8000 in the folder and open localhost:8000/force.html in your browser to see the graph.

## Notes

The spider.py, sprank.py, spdump.py, spjson.py, and force.html files are from Dr. Chuck's course materials (py4e.com) - I didn't write the core algorithm from scratch. What I did do: picked my own second data source, debugged a bunch of environment issues (SSL certificate errors, an outdated bundled version of BeautifulSoup that broke on newer Python), and ran the actual analysis.
