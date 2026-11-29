+++
title = "Hosting on the Small Web"
date = "2026-11-29"
done = true
[[tags]]
tag = "Old/Small Web"
+++

# Hosting on the Small Web

Besides the main HTTP(S) version of this website, I also serve my blog on two smaller web protocols: Gopher and Gemini.  For any article, you can access the same content on another protocol by simply changing the protocol indicator (the `https://` at the start) and the file ending (the `.html` at the end).  Gopher also requires a little extra, like adding the port and some directory changes.  For example this page is available at:
1) [https://fatcullen.com/blog/small_web.html](https://fatcullen.com/blog/small_web.html)
2) [gemini://fatcullen.com/blog/small_web.gmi](gemini://fatcullen.com/blog/small_web.gmi)
3) [gopher://fatcullen.com:70/1/blog/small_web.gophermap](gopher://fatcullen.com:70/1/blog/small_web.gophermap)

For any of these protocols, my main page is simply `(protocol)://fatcullen.com`

Most mainstream browsers can't access Gemini and Gopher pages, to view them you'll need a specialized 'small web browser.'  Personally I'd recommend [Lagrange](https://gmi.skyjake.fi/lagrange/) but there are plenty of options.

---

## What is the Small Web?

The 'small web' is just a general term for websites that are owned by individuals rather than large corporations.  That means sites that are non-commercial, independent, and generally lightweight - as opposed to large algorithm-heavy corporate sites, built for profit.  Under this definition almost any small personal webpage or blog is a part of the 'small web.'

I like browsing the small web a lot.  Without the profit motives of larger platforms you're left with only content someone has produced because *they wanted to.* To me it feels more authentic than content on larger social platforms.  

One issue though is that the distinction between the 'large web' and 'small web' is pretty subjective, and difficult to enforce.  There's little guarantee someone's blog *isn't* tracking your usage data, that they won't start serving you ads in the future, or that their site isn't a unnecessarily large-bloated mess.  

But there is a way to guarantee these things - by using alternative internet protocols which by their very design don't allow these intrusions.  

Every webpage on the modern internet uses HTTP(S) (the Hypertext Transfer Protocol), which is just an agreed upon standard way your browser can communicate and get data from websites.  This comes with all the bells and whistles of the modern internet - HTML, CSS, javascript, and anything else the website's designer feels like.  Gopher and Gemini are alternatives to HTTP, with much stricter rules for the information they send back and forth.  

Both protocols limit websites to essentially just plain text and links, with minimal formatting.  You can imagine Gemini/Gopher sites as being equivalent to plain HTML pages, without CSS or JS.  The lack of scripting or styling limits the ways you can design your site, but on the flip side that also means poor design is impossible (or at least much more difficult)!  It's also nearly impossible to monetize sites on these protocols, so they're exclusively used by hobbyist.  Overall they're a great fit for the small web, perfect for something like a blog (which users affectionately call 'gemlogs' and 'phlogs').  

For a little history on each format:

### Gopher

[The Gopher protocol](https://commons.lib.jmu.edu/cgi/viewcontent.cgi?article=1196&amp;context=selectedworks) was an early alternative to HTTP, which fell into obscurity (think [Betamax vs. VHS](https://en.wikipedia.org/w/index.php?title=Videotape_format_war&amp;oldid=1343706489)).  It's effectively the predecessor to the modern World Wide Web (or more accurately an old estranged cousin of it).  Gopher sites take the form of `.gophermap` files, which can contain only plain unformatted text and links to other files.  It's about as basic as it gets. 

The number of Gopher sites has dropped dramatically since its peak in the early 90's when HTTP overtook it, but it's been steadily increasing for the past decade.  As of 2026, there are roughly 400 known gopher servers.  

![](/images/blog/small_web/surf_with_gopher.png)

### Gemini

[Project Gemini](https://geminiprotocol.net/) is a newer protocol, created in 2019, with the goal of being a more modern small web format.  Websites are written in the `.gemtext` format, sort of like a simplified version of Markdown.  This basic formatting lets Gemini sites look a little better than Gopher sites, while still keeping that small web simplicity.

As of 2024, there were roughly 4,000 known Gemini servers.  

![](/images/blog/small_web/gemini_badge.png)

---

## Why Host on the Small Web

At its core I host on these protocols because I enjoy using them, and I think more people should know about them (and also because it seemed like a neat problem to solve and I was bored).

![](/images/blog/small_web/xkcd554.png)

---

## How do I do it?

Hosting on any of these protocols individually is fairly straightforward, but hosting the same site across all three is an interesting challenge.  Gopher, Gemini, and HTTP all require very different formats for their content, ranging from Gophers plaintext, to Gemini's markdown-lite, to full HTML.  The issue then is getting the same content to look nice across all three, especially special elements like tables, code-blocks, block quotes, and so on.

To do this I use a custom static site generator I built from the ground up in `C++`.  The main pages for each protocol are pre-made, the generator just fills them with info I specify in `TOML` files.  The tricky part is my blog.  I write my blog in markdown, a single format, and then the generator needs to turn it into HTML, gemtext, and a gophermap.

This process starts with `cmark`, the `C` based reference implementation of the CommonMark standard which can parse the markdown into something called an abstract syntax tree (AST), an easy to work with nested structure representing the markdown.  From here `cmark` has a built in renderer to turn the AST into HTML, which is very handy.  Slap on a header and a footer, plus a little post-processing for things like image captions and code syntax highlighting and we have our HTML formatted version.  For Gemini and Gopher no pre-made renderers are available (at least as far as I know) so I had to make my own.  I'll talk about how these work further in a future article, but essentially they just recurse through the AST and apply transformations to the text based on the AST nodes it encounters.  I think the end result is pretty good:

![Example of lists, block quotes, and tables as plaintext taken from the Gopher version of my site](/images/blog/small_web/gopher_example.jpg)

If you'd like to take a look / use it for yourself, the code for my site generator can be found [here.](https://github.com/fatcullen/personal_website/)

As for the hosting itself, standard website hosts like Github Pages won't cut it, since they only allow HTTP(S) traffic.  We need something more customizable.  If you have a good self hosting setup you can use that, otherwise what we're looking for is a virtual private server (VPS), essentially just a remote computer we can configure as we wish.  I use an Oracle always free tier compute instance, since it doesn't cost me anything and is enough for a small site like this, though your needs may vary.  Go to your chosen server and open ports 80 (HTTP), 443 (HTTPS), 70 (Gopher), and 1965 (Gemini).  Then we need servers for each protocol, I use [Caddy](https://caddyserver.com/) for HTTP(S), [Gophernicus](https://github.com/gophernicus/gophernicus) for Gopher, and [Agate](https://github.com/mbrubeck/agate) for Gemini.  Setup for these is pretty painless, just point them at the repo containing your site.  From there point your chosen domain at your server, and you'll be live on the small web!