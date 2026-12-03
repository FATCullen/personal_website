+++
title = "Hitchhiker - Build Log 1"
date = "2026-10-03"
done = false
[[tags]]
tag = "Hardware"
[[tags]]
tag = "CAD"
[[tags]]
tag = "Soldering"
+++

# Hitchhiker - Build Log 1

I love browsing Wikipedia.  It's one of my favourite ways to waste time; I read it during lectures, on the bus, or just whenever I'm bored.  The content is always interesting, usually educational, and best of all seemingly inexhaustible.  Never before in human history has so much knowledge been so centralized and easily accessible.

However I do find some parts of browsing Wikipedia annoying.  For one it requires internet access, which means that sometimes I can't access it and other times I have to use data, which I don't love.  The other issue is that I'm typically accessing it through my phone.  This is fine on its own, but there's a lot of other things you can do on a phone, and I often find myself becoming distracted.  

What I would want in an ideal world is a small 'dumb' device which could host all of Wikipedia offline and not do much else.  This would be an offline handheld source for all the world's information, sort of like a Hitchhiker's Guide to the Galaxy.  Similar devices have been mass produced in the past, most notably there was the [WikiReader](https://en.wikipedia.org/w/index.php?title=WikiReader&oldid=1335981877).

![The WikiReader, and old E-Paper offline Wikipedia browser](/images/blog/hitchhiker_1/wikireader.jpeg)

Unfortunately for me the manufacturers went under in 2014 and when they went so to did the WikiReader.  This means that if I want this device, and if I want it done right, I'm going to have to do it myself.  

---

## Build Log

This build log will be a bit weird since I already have a good amount of the project complete.  I've been working on it on and off for the past several months, but when I started I didn't have a blog set up.  As you'll see I have most of the hardware work done (besides one really tiny really annoying issue I'll get to later) so this first log is mainly a retrospective.  I'll continue creating future logs as I flesh out the software. 

The first step of this project was figuring out what features I wanted.  I came up with the following list:

- Must host all of wikipedia such that it can be read offline
    - Should include the ability to search pages and follow in-article links, since falling down a link rabbit hole is half the point of browsing wikipedia
    - Should include all reasonable page content.  This means almost everything except images / videos / other media, since those take up an enormous amount of space. The WikiReader removed more difficult elements like tables, but I'd like to include these
- Must be pocket sized and portable (decent battery life) such that it can be used on the go
- Should have the user interface in the terminal (a TUI rather than a GUI) just because I like the aesthetic
- Should have some input method other than a touch screen, since at that point it's just a phone, and then what's the point
- Could be extendable, for example with expansion ports for extra hardware or added features

With these specs in mind I started rooting around in my big-box-of-elctronics&trade; to figure out a part list.  The main processor will need to perform searches across a fairly large set of data and do some decently intensive parsing / formatting so it needs at least a little power, but we also want something that would let us have halfway decent battery life.  I found a spare Raspberry Pi Zero 2W sitting around and decided it would be just about perfect.  I also had a handful of spare 18650 Li-Ion cells so I figured I'd use those.  

From there everything else just sort of fell into place; I selected a basic power supply, screen and video driver, plus some push-buttons.  Taking inspiration from [this build](https://www.youtube.com/watch?v=rnwPmoWMGqk) by abe's projects I decided to included a [5-pin Dk925A-10M](https://cdn.shopify.com/s/files/1/0174/1800/files/DK925A-10M.pdf?v=1643016288) expansion port so that I could build expansion modules in the future.

![abe's projects portable computer, which is were I got the idea for the expansion port](/images/blog/hitchhiker_1/abes_projects.jpg)

I also threw in an audio jack for good measure since MP3 playing seemed like a nice feature.  The final parts list looked something like this (prices in CAD):

| Price | Part |
| :---: | :--- |
| 22$ | [Raspberry Pi Zero 2 W](https://www.pishop.ca/product/raspberry-pi-zero-2-w/) |
| 30$ | Generic 5 inch LCD with driver board (off Amazon I think) |
| 9$ | [bq25185 USB charger](https://www.adafruit.com/product/6092) |
| 20$ | 64 GB SD-Card |
| 18$ | [Mini HDMI breakouts](https://www.pishop.ca/product/diy-hdmi-cable-parts-straight-mini-hdmi-plug-adapter/) and [ribbon cable](https://www.pishop.ca/product/diy-hdmi-cable-parts-10-cm-hdmi-ribbon-cable/) |
| 15$ | 2x 18650 Battery |
| 7$ | [Expansion port (pack of 5)](https://www.pishop.ca/product/breakout-garden-i2c-connector-pack-of-5/) |
| 10$ | Misc parts from my university electronics supply store, including 5x 12mm tactile buttons ([like these](https://www.pishop.ca/product/tactile-switch-buttons-12mm-square-6mm-tall-x-10-pack/)), an audio jack breakout ([like this](https://www.sparkfun.com/sparkfun-audio-jack-breakout.html) [plus this](https://www.sparkfun.com/audio-jack-3-5mm.html)), a power switch ([like this](https://www.pishop.ca/product/mini-power-switch-spdt/)), and a handful of screws |
| **131$** | **TOTAL** |

---

## Handling Input

You may notice that the only input related components in my parts list are 5 tactile buttons.  That isn't very many, especially given that we need to be able to type on this device to search for articles.  So what gives? Surely 5 buttons can't be enough to mimic a whole keyboard... can they?

One of the more unique features I had to design for this device was the input scheme.  I didn't want to just use a touch screen (because that seemed boring) and adding a keyboard would either mean shrinking the screen and using a tiny impossible to type on mini keyboard, or massively expanding the project such that it was no longer a handheld.

Funnily enough the answer to this came from a random Wikipedia article I had read years ago about an obscure hand counting system called [finger binary](https://en.wikipedia.org/w/index.php?title=Finger_binary&oldid=1341252380).  Everyone knows how to count to five on their hand, but there's a much more efficient way: count in binary using your fingers as if they were bits!  This lets you count all the way up to 31.

![Example of finger binary counting up to 31](/images/blog/hitchhiker_1/finger_binary.gif)

I figured I could place five buttons around the device such that when you held it one button was under each finger.  Then by interpreting button presses like finger binary I could discern up to 31 unique inputs.  As it turns out this method of input existed already, it was called a [chorded keyboard](https://en.wikipedia.org/w/index.php?title=Chorded_keyboard&oldid=1384750293) (most commonly used by stenographers).  

By reserving the 31st key for swapping to a second set of symbols (like a shift key) I had a total of 60 input slots to work with, which I laid out as follows (lowest bit as pinky, highest as thumb):

|  Mode 1   | **__000** | **__001** | **__010** | **__011** | **__100** | **__101** | **__110** | **__111** |
| :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: |
| **00___** | N/A | A | B | C | D | E | F | G |
| **01___** | H | I | J | K | L | M | N | O | 
| **10___** | P | Q | R | S | T | U | V | W | 
| **11___** | X | Y | Z | space | enter | DEL | ESC | *swap* |

|  Mode 2   | **__000** | **__001** | **__010** | **__011** | **__100** | **__101** | **__110** | **__111** |
| :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: |
| **00___** | N/A | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| **01___** | 8 | 9 | 0 | " | $ | , | - | . | 
| **10___** | / | \ | < | = | > | @ | _ | ~ | 
| **11___** | EOF | STP | INT | space | enter | DEL | ESC | *swap* |

---

## CAD

Next up was designing the case.  All my previous CAD experience had been in a university lab which shelled out the money for a SolidWorks license but I don't have that kind of cash, so instead I used OnShape.  

Getting the case just right was a very long and iterative process.  I started with a box just wide and long enough to hold the screen, and just deep enough for the batteries, essentially the minimum possible size given my components.  From there I decided where each of my boards would go, the location of the buttons along the outside, and where to put the ports.  Then it was just a matter of carving out the needed holes and adding mounting points for each component.  

For the buttons I designed thin flexible flaps into the case with mounting points for the buttons underneath.  Pushing on these flaps activated the buttons inside the case, providing a much larger surface to press on.  I also carved out a corner of the device so that it sat in my hand better and my fingers covered the buttons naturally (unfortunately the button layout means the Hitchhiker is for right hand use only, sorry lefties).

![Bottom up view of the Hitchhiker final design.  Along the bottom are the expansion port, the USB-C charging port, and the audio jack, and at the top right is the thumb button](/images/blog/hitchhiker_1/model_view_1.jpg)

![Top down view of the Hitchhiker final design.  The power switch is on the left, and the four finger buttons run down the side.](/images/blog/hitchhiker_1/model_view_2.jpg)

As I went I printed out the case several times so I could test how things fit together, and make sure there weren't any issues.  I'd print, do a test assembly, improve the design, repeat.  The final case was version 9 (though I don't think I printed out every single version).  

![Graveyard of test Hitchhiker cases](/images/blog/hitchhiker_1/cad_graveyard.jpg)

It was during this testing phase that the project ran into its first snag.  On one of the revisions I had raised one of the supports for the screen too high, and while doing a test assembly it bent and broke the screen.  This was annoying but at least it was an easy fix, it just meant shelling out 20$ for a replacement.

---

## Putting it All Together

When I started this project I had planned to use the soldering station in my university's prototyping center for assembly.  However the university had other plans, they removed the soldering station to make way for more 3D printers!  According to them not enough people were using it to justify keeping it around, which could be true but that doesn't make it any less annoying.  

This meant I was on my own, so I picked up a [pinecil portable soldering iron](https://pine64.org/devices/pinecil/).  It wasn't quite as good as a proper soldering station but was enough to get the job done.  With some sketchy leaded solder from a small chinese hardware store and a wet paper towel as a makeshift solder sponge, I got to work.  

![My janky soldering setup.  I also didn't have a wire cutter, so I was using toenail clippers](/images/blog/hitchhiker_1/soldering.jpg)

Once I had power and charging hooked up I ran a quick test to make sure nothing was catastrophically wrong.  To my surprise it actually booted!

![It's alive!](/images/blog/hitchhiker_1/test_run.jpg)

From there I just finished up the soldering.  Each of the input buttons got hooked up to a generic GPIO pin on the Pi, with GPIO 12 and 13 reserved for the audio jack so it could output PWM audio.  There's no filtering on the signal so the audio quality is atrocious, but I think it adds character.  

Lastly for the expansion port I had a wiring plan that would allow it to interface over both I2C and UART.  I connected both the SDA/SLC pins for I2C and the RX/TX for UART up to the same pins, and used a third pin as a control (CTRL).  Then whatever was plugged into the port could bring the control pin high or low to indicate which communication protocol it wanted.  I contemplated using voltage dividers on the expansion modules to indicate more communication protocols by bringing the voltage to different ranges, but Pi Zero's don't have any ADC pins.  So I2C and UART it is.  

![Pin-out plan for the expansion port](/images/blog/hitchhiker_1/expansion.jpg)

Finally after an eternity of soldering I made the last connection and was ready to close the project up!  You can see the finished product below.  The blue board above everything else in the image is the screen driver, which connects to the Green Raspberry Pi below it through an HDMI ribbon cable at the bottom and to the LCD screen through a flexible PCB at the top.  Then you can also see the red audio jack breakout in the bottom right and the power management / charging board in the bottom middle.  The two blue cylinders at the top are the 18650 rechargeable batteries.

![Final wiring](/images/blog/hitchhiker_1/finished.jpg)

I did run into one more small issue here, a prong intended to keep the expansion port from moving was pressing on the HDMI ribbon cable and preventing me from closing the cae.  Luckily the prong wasn't really necessary, and an exacto-knife and pliers made quick work of it.

![Improvising](/images/blog/hitchhiker_1/improvising.jpg)

---

## The Stupid Power Issue

Once assembly was done I started on some more intensive testing, and quickly ran into an issue.  Every so often when turning on the Hitchhiker it would power off and reboot right at the end of its start-up sequence.  By playing around with the order the Pi was turning on different components and adding some delays I was able to narrow down the issue: it would always restart right when it began initializing the Wifi module.  

It turns out the issue was my power supply.  The tiny charger board I was using was rated to supply 1A, which was fine during normal operation and was even fine when the Wifi chip was running normally.  The problem was that the Wifi chip start-up drew a little extra power, and sometimes this would be just enough to cross that 1A threshold and trigger a temporary cut of the power supply.  

During normal use of the Hitchhiker this wouldn't really be a problem.  The whole goal is for this thing to be fully offline, I could just disable the Wifi chip entirely.  Unfortunately I will need the Wifi while I'm working on the software since without a keyboard the only way I can access and change the system is over SSH, and that needs Wifi.  

There is an easy fix that would probably do the trick, all I need is a relatively large decoupling capacitor across the power and ground lines to provide extra current during startup.  At the moment though I don't have a capacitor large enough on hand, and I really don't feel like paying for shipping for a single capacitor.  I've decided to just wait until I'm back at my university in the Winter so I can get it for cheap from the electronics store ([RigidWare](https://www.engsoc.uwaterloo.ca/resources/ridgidware/), my beloved!).  

Everything else works fine, but this one tiny missing capacitor means I kind of just have to sit on this project until the new year... oh well.  I might do some work on the software in the mean time, and whatever happens I'll post more updates here once there's more progress, so stay tuned!

![The final product (minus one capacitor)](/images/blog/hitchhiker_1/closed.jpg)