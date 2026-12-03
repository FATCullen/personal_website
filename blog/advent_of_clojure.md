+++
title = "Advent of Clojure (Advent of Code 2026)"
date = "2026-12-01"
done = true
[[tags]]
tag = "Clojure"
[[tags]]
tag = "Software"
+++

# Advent of Clojure (Advent of Code 2026)

Around a week ago I started learning the Clojure programming language, mostly just to try out functional programming.  I've primarily been following along with Aphyr's [Clojure From the Ground Up](https://aphyr.com/tags/clojure-from-the-ground-up), which is wonderfully written, I'd recommend it.  I hadn't planned for it but [Advent of Code](https://adventofcode.com/2026) started this week and I figured it would be a great chance for some practice, so this document will follow me solving each days challenge in Clojure.

Since this is a new language for me this probably won't be very good code... but I'm hoping it will help me get more familiar with the language and it's syntax.   I plan to update this for each of the 12 days of the event, you can view my workspace and code [here](https://github.com/FATCullen/advent2026).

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

Running `(day1 <)` and `(day1 >)` gives us our answers.  This isn't necessarily an efficient implementation but on a data set this small it's acceptable.  It's pretty trivial to implement this in `O(log(n))` which is what this algorithm is, though I believe optimally you could get it down to `O(n)`.

---

## Day 2

Today's problem revolved around stepping along a list of repeating colours based on a sequence of moves (for example, the repeating pattern is `roygbvroygbvroyg...` and your sequence of moves might be `ogrb...` starting from the first tile and only moving forwards).  Our job is to find out how far a given sequence of moves will take us.  To start I applied a little preprocessing to the input string to turn the characters into numbers based on their position in the repeating pattern(`r -> 0`, `o -> 1` ... `v -> 5`).  This was all without code, just a quick little `Cmd+F` find and replace.  From there I could reuse my `parse-lines` function from yesterday to read the sequence of moves into a list.  A little recursive function can calculate our answer:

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

In retrospect I should have just gone with this coordinate lookup approach from the start, it would have meant a lot more reusable code between the two parts and probably would have made the part 1 solution much better (although on the other hand I kind of like the bitwise solution).