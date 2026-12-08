+++
title = "Advent of Clojure - Week 1"
date = "2026-12-01"
done = true
[[tags]]
tag = "Clojure"
[[tags]]
tag = "Software"
+++

# Advent of Clojure - Week 1

Around a week ago I started learning the Clojure programming language, mostly just to try out functional programming.  I've primarily been following along with Aphyr's [Clojure From the Ground Up](https://aphyr.com/tags/clojure-from-the-ground-up), which is wonderfully written, I'd recommend it.  I hadn't planned for it but [Advent of Code](https://adventofcode.com/2026) started this week and I figured it would be a great chance for some practice, so this document will follow me solving each days challenge in Clojure.

Since this is a new language for me this probably won't be very good code... but I'm hoping it will help me get more familiar with the language and it's syntax.  I plan to update this for each of the 12 days of the event, you can view my workspace and code [here](https://github.com/FATCullen/advent2026).

---

## Day 1

Today's challenge involved finding the product of the 3 most and least common integers in a large list.  The first step was reading the raw data into a list in Clojure, which wasn't something I'd done before.  Luckily the next chapter I had to read in Aphyr's guide ([this chapter on logistics](https://aphyr.com/posts/311-clojure-from-the-ground-up-logistics)) covered it, and a quick read gave me what I needed.  To start I wrote small function using basic io to read each line of an input document, parse it to an `int`, and return a list of the results:

```clojure
(require '[clojure.java.io :as io])
(defn parse-lines [file-path]
  (with-open [rdr (io/reader file-path)]
    (doall (map #(Integer/parseInt %) (line-seq rdr)))))
```

From here Clojure's built in `frequencies` operator basically gives us the answer.  It takes a list and returns a map where the value of any key is the number of times it appeared in the list.  Just running this on the input gives an output where I could eyeball the answers, but a little extra code can automate picking out the top or bottom three entries.  I use `(sort-by val` to sort the map by its values, then the `take`, `map key`, and `reduce *` operations take the first 3 elements from the sorted list and multiply their keys, giving us our answer.  

```clojure
(defn day1 [sort] 
  (reduce * (map key (take 3 
    (sort-by val sort 
      (frequencies 
        (parse-lines "resources/day1.txt")))))))
```

Running `(day1 <)` and `(day1 >)` gives us our answers.  This isn't necessarily an efficient implementation but on a data set this small it's acceptable.  It's pretty trivial to implement this in `O(n)` which is what this algorithm is, though I believe optimally you could get it down to `O(log(n))`.

---

## Day 2

Today's problem revolved around stepping along a list of repeating colours based on a sequence of moves (for example the repeating pattern is `roygbvroygbvroyg...` and your sequence of moves might be `ogrb...` starting from the first tile and only moving forwards we would hit indexes 2, 4, 7, 11).  Our job is to find out how far a given sequence of moves will take us.  To start I applied a little preprocessing to the input string to turn the characters into numbers based on their position in the repeating pattern(`r -> 0`, `o -> 1` ... `v -> 5`).  This was all without code, just a quick little `Cmd+F` find and replace.  From there I could reuse my `parse-lines` function from yesterday to read the sequence of moves into a list.  A little recursive function can calculate our answer:

```clojure
(defn day2p1
  ([steps]
    (+ 1 (day2p1 steps 1)))
  ([steps, current] 
    (if (seq steps)
      (+ (+ (mod (- (first steps) current 1) 6) 1) 
         (day2p1 (rest steps) (first steps))) 
      0)))
```

The `(+ (mod (- (first steps) current 1) 6) 1)` is just a whole bunch of math to calculate the number of steps to move forward based on our `current` position and the next position (`first steps`).  Then we recur with our new position and remaining steps (`rest steps`) and add this to our answer.  If no steps remain we return 0 and end the recursion.  The top single argument version of the function just adds `1` to our result, since we start out on step 1.  Running `(day2p1 (parse-lines "resources/day2p1_processed.txt"))` gets us our answer.  

The second part asks us to re-order our string so that we move as far as possible.  It's pretty easy to see that it would be optimal to have all like colours grouped together, since stepping from any colour to itself always takes 6 moves, the longest possible distance.  Then when we run out of that colour we should step to whatever is right before it, such that we take 5 moves swapping colours.  This means we just need the moves in groups in the order `rvbgyo`.  This is pretty easy, we just define a custom `priority` map for the characters and use that to sort the string with Clojure's built in `sort-by` function.  From there we apply the same preprocessing and function from part 1 to get our answer.

```clojure
(def priority {\r 0, \o 5, \y 4, \g 3, \b 2, \v 1})

(defn day2p2 [file-path] 
  (apply str (sort-by #(get priority % 99) (slurp file-path))))
```

If we wanted to cheat a little we don't really need this sorting at all, in fact we don't need to now anything about he input other than its length!  The answer will always be `6 * (length input) - 5`, can you see why?

---

## Day 3

Today was the first significant step up in difficulty.  The first part involved searching a grid full of points for the number of squares the points formed (only counting squares straight along the grid-lines).  For example a grid like this would have 5 squares, 4 small ones and 1 big one:

```plaintext
#.#.#
.....
#.#.#
.....
#.#.#
```

First I applied a bit of preprocessing just like in the last problem, this time turning the `#`'s to `1` and the `.`'s to `0`.  Then I could interpret each row as a binary number!  Because the input is so long we have to use BigIntegers for this (note that we're not using Clojure's BigInt because it's harder to do bit manipulation on). A slightly modified version of the parsing function covers ingesting our data (note we map to a vector rather than a list, since we'll need to do index lookups):

```clojure
(defn parse-binary [file-path]
  (with-open [rdr (io/reader file-path)]
    (mapv #(BigInteger. (str/trim %) 2) (line-seq rdr))))
```

Next we're going to need a lot of recursion.  First as an outer shell we have a function which handles going through the input grid, running a check on every row, and returning the sum of all the checks:

```clojure
(defn day3p1 [grid current] 
  (if (< current (count grid)) 
    (+ 
      (check-row grid current 1) 
      (day3p1 grid (inc current))) 
    0))
```

Now to actually run that check.  For the row that we're checking we recurse through and check it against every row below it.  We do a bitwise `.and` to check all bits those two rows have in common.  We also have a helper to form a `check` integer, which has the same spacing between it's `1`'s as the two rows have spacing between each other (for example if the rows are 2 apart, the check string is `1001`).

```clojure
(defn make-check [spacing]
  (if (zero? spacing) 
    (biginteger "1") 
    (.add BigInteger/ONE (.shiftLeft (biginteger "1") spacing))))

(defn check-row [grid, target-row, spacing]
  (if (< (+ target-row spacing) (count grid)) 
    (+ 
      (check-spacing 
        (.and (get grid target-row) (get grid (+ target-row spacing))) 
        (make-check spacing)) 
      (check-row grid target-row (inc spacing)))
    0))
```

That all gets passed to one final layer of recursion, `check-spacing`.  This just shifts the `check` integer along the result of the `.and` and adds `1` to the square count every time it matches (hopefully you can see why that would indicate a square):

```clojure
(defn check-spacing [row check]
  (if (<= check row) 
    (+ (if (= (.and row check) check) 1 0) (check-spacing row (.shiftLeft check 1))) 
    0))
```

Running `(day3p1 (parse-binary "resources/day3_processed.txt") 0)` gets us our answer.  This isn't necessarily the most efficient but it lets us do all the logic through pure bitwise operations, so it's fairly quick.  

Unfortunately this method falls apart completely for the second part of the challenge.  Here the restriction of the squares being grid-aligned is removed, squares can be rotated any amount and still be valid.  This means corners can be split across 4 different rows... we're going to need a completely different approach.

Instead of binary we're going to have to do the actual smart thing and make a lookup table of coordinates.  Using a function like this we can take our parsed binary input from the first question and turn it into a map where the keys are `y` positions and the value is a set of all valid `x` positions for that `y`:

```clojure 
(defn coordinate-map [grid]
  (reduce-kv
    (fn [index y row]
      (loop [x 0
             index index]
        (if (< x (.bitLength ^BigInteger row))
          (recur
            (inc x)
            (if (.testBit ^BigInteger row x)
              (update index y conj x)
              index))
          index)))
    (zipmap (range (count grid)) (repeat #{}))
    grid))
```

Then it's time for more recursion!  We run through our map and perform a check on every valid point we find.  Note that I'm using the proper `recur` syntax here instead of the 'naive' recursion I've been doing in the past questions because the recursion gets so deep we would hit a stack overflow.

```clojure
(defn day3p2 [coords]
  (loop [x 0 y 0 acc 0]
    (if (< x (count coords)) 
      (if (< y (count coords)) 
        (recur (inc x) y (+ acc (if (contains? (get coords y) x) (check-all-rotations coords x y) 0)))
        acc)
      (recur 0 (inc y) acc))))
```

The second layer of recursion uses essentially the same function again to run through every point after the first.  Each pair gets passed to a final `check-diagonals` function to see if they form a square:

```clojure
(defn check-all-rotations [coords x1 y1]
  (loop [x2 (inc x1) y2 y1 acc 0]
    (if (< x2 (count coords)) 
      (if (< y2 (count coords)) 
        (recur (inc x2) y2 (+ acc (if (contains? (get coords y2) x2) (check-diagonals coords x1 y1 x2 y2) 0)))
        acc)
      (recur 0 (inc y2) acc))))
```

Finally the `check-diagonals` function, which is where the magic happens.  It treats the two input points as opposite corners of a square.  Using the diagonal between them it calculates where the other two corners would be and makes sure they are both valid points on the grid.  Then if both exist in our coordinate lookup we have a square!  

```clojure
(defn check-diagonals [coords x1 y1 x2 y2] 
  (let [dx (- x2 x1) dy (- y2 y1)] 
    (let [x3 (/ (- (+ x1 x2) dy) 2) y3 (/ (+ y1 y2 dx) 2)
          x4 (/ (+ x1 x2 dy) 2) y4 (/ (- (+ y1 y2) dx) 2)]
      (if (and (integer? x3) (integer? y3) (integer? x4) (integer? y4)) 
        (if (and (contains? (get coords y3) x3) (contains? (get coords y4) x4)) 1 0)
        0))))
```

It's worth noting that since every square has two diagonals they will each be counted twice, but that's easily fixed with a little division.  `(/ (day3p2 (coordinate-map (parse-binary "resources/day3_processed.txt"))) 2)` gives our answer.

On the one hand I probably should have just gone with this coordinate lookup approach from the start, it would have meant a lot more reusable code between the two parts and probably would have made the part 1 solution much better.  On the other hand I kind of like my hacky bit-wise part 1 solution, and hindsight is always 20/20.

---

## Day 4

Todays problem was tricky, though maybe a bit easier than yesterday.  Most of my struggle with this one wasn't finding the solution, but instead representing it nicely in Clojure. 

For this problem we are given several 'barcodes' which are strings made from the characters `r,o,y,g,b,v` (the colours of the rainbow) or the blank space represented by `?`.  For example a barcode might look like `?g???g?br`.  Our job is to find the length of the shortest string which can cover the barcode when repeated.  For our example a string like `rgob` (length 4) would repeat to form `rgobrgobr` which covers `?g???g?br` without conflict.

A naive solution would be running through all possible strings and checking if they cover the target, but this would be horribly inefficient (`O(n^6)`!).  There's a much better way.  My solution relies on the observation that we don't actually need to know the covering string at all, just how long it is.  This means we just have to find the shortest distance over which our barcode permits a repeating pattern, which can be done by chopping it up into pieces of that size and merging them down into a single block while checking to make sure there are no conflicts.  

To start we have, you guessed it, a little preprocessing.  Each character in the barcode gets mapped to a different number, with the blank `?` becoming zero and the others mapping to the first 6 **odd** integers (you'll see why later).  This means `r -> 1`, `o -> 3`, ... `v -> B` (crossing into hex at the end).  Then we have a little ingestion algorithm to turn the input file of many barcodes into a list of lists of individual digits (`01B03` becomes `[0 1 11 0 3]`):

```clojure
(defn parse-list-digits [file-path]
  (with-open [rdr (io/reader file-path)]
    (doall (vec (for [line (line-seq rdr)] (mapv #(Character/digit % 16) line))))))
```

Then we have an outer function which takes our list of every barcode and runs our minimum length check on each individually. It returns the sum of all their minimum lengths, since that's the answer Advent of Code wants:

```clojure
(defn day4 [codes] 
  (loop [item 0 acc 0] (
    if (< item (count codes)) 
      (recur (inc item) (+ acc (process-code (get codes item)))) 
      acc)))
```

The individual codes get passed to the `process-code` function, which is just another loop.  It runs through all possible `block-length`s for the repeat and passes them off to the `can-fold` function to see if the string can fold to that interval.  If it is we return it, since it's the shortest valid length, and if instead we reach the end of the string without finding a repeat we just return the total length of the string (meaning it can't be shortened):

```clojure 
(defn process-code [code] 
  (loop [block-size 1] 
    (if (< block-size (count code))
      (if (can-fold code block-size) 
        block-size
        (recur (inc block-size)))
      block-size)))
```

Finally the `can-fold` function, which is where the magic happens.  It starts by using Clojure's built in `partition-all` function to split the barcode up into blocks of our desired length (`(partition-all 2 [1 2 3 4 5])` returns `([1 2] [3 4] [5])`).  Then we initialize a results array, and start merging each of the partitions into it.  We use `(mapv + ...)` to add the next partition to the result index by index.  Since every valid character was mapped to an odd integer, we know that any even integers in the result is from two characters overlapping.  We use another `mapv` with an `even?` check to find these, and divide them by 2.  Then, for each index in the result we check that it either matches the same index in the old result or the partition we're currently merging.  This filters out any conflicts (places where the result and new partition diverge).  If we detect a conflict that means this block size doesn't work and we return `false`, otherwise we `recur` and merge the next block.  If all blocks have been merged without conflict we have a working size, and can return `true`!

```clojure
(defn can-fold [code block-size] 
  (let [parts (vec (partition-all block-size code))] 
    (loop [current 0 result (vec (repeat block-size 0))] 
      (if (< current (count parts)) 
        (let [new-result (mapv #(if (even? %) (quot % 2) %) (mapv + (get parts current) result))]
          (if (every? true?
                (map (fn [new old part]
                   (or (= new old) (= new part))) new-result result (get parts current)))
            (recur (inc current) new-result) 
            false))
        true))))
```

The main bug I ran into during this problem was mismatches between Clojure's `list` and `vector` data structures.  `partition-all` returns a `list` structure but I was assuming it was a `vector` which caused unexpected behaviour when I used the `get` function on it later.  This made `can-fold` always return `true`, which was a very annoying issue to sort out.  In any case I got it working, and running `(day4 (parse-list-digits "resources/day4_processed.txt"))` gives us our answer.  

Part 2 for today was trivial, it just involved concatenating all 4,000 or so individual barcodes into one and finding the shortest covering string for that.  This might pose a problem for an inefficient part 1 solution, but with my approach (which I believe is `O(n^2)`?) it was simple.  Removing the `\n`'s from the input and running the same command completes and returns our answer in about 3 seconds.  

---

## Day 5

Today's problem was pretty fun, it involved finding numbers that could be reached by a series of specific operations (the problem problem description portrayed this as pressing buttons on a microwave to enter different cooking times, hence all the microwave-related terminology in my solution).  More specifically we start with the number zero and can do any of the following operations:

- `[A]` appends whateer number `A` is to the end of the current time
- `[*A]` multiplies the time by `A`
- `[/A]` divides the current time by `A` (rounding down)
- `[A->B]` replaces all instances of `A` with `B`
- `[oct]` replaces the number with its octal representation
- `[bksp]` removes the last digit

The specific commands I got were `[9] [bksp] [*9] [/2] [*5] [oct] [1->9] [0->2] [3]`.  The first part of the problem was to find the sum of all numbers that could be reached by at most 3 button presses.  

To start I set up a function that applied any of these operations to a given integer (note the I added a `:nop` for no operation, and that `:/2` became `:div2` due to Clojure's naming requirements):

```clojure
(defn microwave-command [expr num]
  (cond
    (= expr :nop)  num
    (= expr :9)    (+ 9 (* 10 num))
    (= expr :bksp) (quot num 10)
    (= expr :*9)   (* 9 num)
    (= expr :div2) (quot num 2)
    (= expr :*5)   (* 5 num)
    (= expr :oct)  (Integer/parseInt (format "%o" num))
    (= expr :1->9) (Integer/parseInt (str/replace (str num) "1" "9"))
    (= expr :0->2) (Integer/parseInt (str/replace (str num) "0" "2"))
    (= expr :3)    (+ 3 (* 10 num))
    :else (println "error")))
```

Then all we need to do is run all 3 long permutations of the commands, merge the results into a set to avoid duplicates, and return the sum (since we added a `:nop` this also covers all 1 and 2 long sequences, in addition to the 3 long ones):

```clojure
(def commands #{:nop :9 :bksp :*9 :div2 :*5 :oct :1->9 :0->2 :3})

(defn day5p1 [] 
  (reduce +
    (into #{} 
      (for [x commands y commands z commands] 
        (->> 0 (microwave-command x) (microwave-command y) (microwave-command z))))))
```

For the next part we needed to find all numbers that could be reached with *any* number of button presses (provided the number never goes above `9999`).  For this we set up a loop which tracks our current `frontier` (all new numbers added in the last round) and the current `result` set.  Then we find all numbers which can be reached by applying any of the `commands` to the `frontier` and filter out any greater that `9999` or already contained in our answer to avoid loops (using the `into` and `set/select` functions).  Finally we check if we've found any new numbers.  If so we add them to our result and recur to find what we can reach from the new frontier, otherwise we return our result.  

```clojure
(defn day5p2 []
  (reduce +
    (loop [frontier #{0} result #{}]
      (let [next 
        (set/select #(and (< % 10000) (not (contains? result %)))
          (into #{} (for [expr commands num frontier] 
            (microwave-command expr num))))]
        (if (empty? next) result
          (recur next (set/union result next)))))))
```

Both parts today take no input, so just `(day5p1)` and `(day5p2)` gets us our answers.  

---

## Day 6

Another fun one today, this one involved a grid of 'lights' where we're told the connections between different lights but not where any given light is placed.  For example the input:

```plaintext
7-8
6-9,8
1-4,6
5-7,6,2
9-2,4
3-1
8-3
```

Might represent the grid:

```plaintext
4--9--2
|  |  |
1--6--5
|  |  |
3--8--7
```

The first part involves finding the number in the middle of the grid.  To start we need to ingest the data.  I did some preprocessing to remove the `-` and `,` characters leaving me with just the numbers, then used another simple file parsing function to read this as a list of lists:

```clojure 
(defn parse-list-lists [file-path]
  (with-open [rdr (io/reader file-path)]
    (doall (for [line (line-seq rdr)] 
      (doall (map parse-long (str/split (str/trim line) #"\s+")))))))
```

Then another function to process that list into a map of all the connections. We recurse through and for each pair in each list connect our start to the destination *and* connect the destination back to the start:

```clojure 

(defn form-connections-map [file-path]
  (let [result (atom {})]
    (loop [raw (parse-list-lists file-path)]
      (if (empty? raw)
        result
        (let [current (first raw)]
          (do 
            (doseq [x (rest current)]
              (swap! result update (first current) (fnil conj #{}) x) 
              (swap! result update x (fnil conj #{}) (first current)))
            (recur (rest raw))))))))
```

Now we can find out some basic info about our grid.  A size check shows exactly 1681 nodes, meaning it is a `41x41` grid.  Then we can also find the 4 corner nodes as they should be the only 4 lights on our grid connecting to only 2 neighbours.  A simple filter gives us the ID's `1625, 280, 395, 1276`:

```clojure 
(defn find-corners [con-map]
  (for [[key val] con-map :when (= 2 (count val))] key))
```

Now to find the centre.  Since the grid is `41x41` we know the centre must be exactly `40` connections away from any given corner (`20` vertical and `20` horizontal).  Then by finding the node that is exactly 40 moves away from *every* corner we have the centre. The function `find-all-at-distance` uses a simple recursive loop to find all nodes a set number of moves away from another (keeping track of the last set we visited in `prev` to avoid recursion), and then `day6p1` finds all nodes `40` moves from each corner and returns the intersection of all 4 (which is the centre):

```clojure 
(defn find-all-at-distance [con-map start distance]
  (loop [frontier #{start} prev #{} depth distance] 
    (if (= 0 depth) 
      frontier
      (let [next-frontier (set/difference (reduce into #{} (for [x frontier] (get con-map x))) prev)] 
        (recur next-frontier frontier (dec depth))))))

(defn day6p1 [file-path] 
  (let [con-map @(form-connections-map file-path)]
  (apply set/intersection (for [corner (find-corners con-map)]
    (find-all-at-distance con-map corner 40)))))
```

For part 2 we need to find the coordinates of the point `2026`, with the orientation and translation of grid given by the fact that point `1` is at `47,30` and point `2` is at `29,59`.  The only function I used for this one was a slight variation of the `find-all-at-distance` function which finds the distance between a `start` point and a `target` point:

```clojure
(defn find-distance [con-map start target]
  (loop [frontier #{start} prev #{} depth 0] 
    (if (contains? frontier target) 
      depth
      (let [next-frontier (set/difference (reduce into #{} (for [x frontier] (get con-map x))) prev)] 
        (recur next-frontier frontier (inc depth))))))
```

From here it was all basic math.  We pick two non-diagonal corners of the grid and give them arbitrary coordinates (I chose to place node `280` at `0,0` and `1625` at `0,40`).  Running `find-distance` we find the following distances between the points and the corners:

```plaintext
1->280 = 17
1->1625 49
2->280 = 64
2->1625 38
```

Solving as a system of equations (given our assumed positions for `280` and `1625`) places point `1` at `13,4` and point `2` at `31,33`.  To translate these to the known positions of `1` and `2` we get these transformations: `x'=-x+60` and `y'=y+26`.  Then we can just run the corner distance check on point `2026`, solve the system of equations to find it's position, and apply the translations to get our answer.  

---

## Week 2

This document was getting long so I decided to split it up, you can see the second half of my solutions [here](https://fatcullen.com/blog/advent_of_clojure_2.html).