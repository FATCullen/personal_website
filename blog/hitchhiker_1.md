+++
title = "Hitchhiker - Build Log 1"
date = "2026-10-03"
done = false
[[tags]]
tag = "Unfinished"
+++

# Hitchhiker - Build Log 1

I love browsing Wikipedia.  It's one of my favourite ways to waste time; I read it during lectures, on the bus, or just whenever I'm bored.  The content is always interesting, usually educational, and best of all seemingly inexhaustible.  Never before in human history has so much knowledge been so centralized and easily accessible.  I think it's by far the best website on the modern internet.  

However I do find some parts of browsing Wikipedia annoying.  For one it requires internet access, which means that sometimes I can't access it and other times I have to use data, which I don't love.  The other issue is that I'm typically accessing it through my phone.  This is fine on its own, but there's a lot of other things you can do on a phone, and I often find myself becoming distracted.  

What I would want in an ideal world is a small 'dumb' device which could host all of Wikipedia offline and not do much else.  This would be an offline handheld source for all the world's information, sort of like a Hitchhiker's Guide to the Galaxy.  Similar devices have been mass produced in the past, most notably there was the [WikiReader](https://en.wikipedia.org/w/index.php?title=WikiReader&oldid=1335981877).  Unfortunately for me the manufacturers went under in 2014 and when they went so to did the WikiReader.  This means that if I want this device, and if I want it done right, I'm going to have to do it myself.  

---

## Build Log

This build log will be a bit weird since I already have a good amount of the project complete.  I've been working on it on and off for the past several months, but when I started it I didn't have a blog set up, so I'm just writing about it now.  As you'll see I already have almost all the hardware work done (besides one really tiny really annoying issue) so that part will mostly be a retrospective.  I'll continue creating future build logs as I flesh out the software. 

The first step of this project was figuring out what features I wanted.  I came up with the following:

- Must host all of wikipedia such that it can be read offline
    - Should include the ability to search pages and follow in-article links, since falling down a link rabbit hole is half the point of browsing wikipedia
    - Should include all reasonable page content.  This means almost everything except images / videos / other media, since those take up an enormous amount of space. The WikiReader removed more difficult elements like tables, but I'd like to include these
- Must be pocket sized and portable (decent battery life) such that it can be used on the go
- Should have the user interface in the terminal (a TUI rather than a GUI) just because I like that aesthetic
- Should have some input method other than a touch screen, since at that point it's just a phone, and then what's the point
- Could be extendable, for example with expansion ports for extra hardware or added features

With these specs in mind I started rooting around in my big-box-of-elctronics&trade; to figure out a part list.  The main processor will need to perform searches across a fairly large set of data and do some decently intensive parsing / formatting so it needs at least a little power, but we also want something that would let us have halfway decent battery life.  I found a spare Raspberry Pi Zero 2W sitting around, which I decided would be just about perfect.  From there 

