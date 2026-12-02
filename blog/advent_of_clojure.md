+++
title = "Advent of Clojure (Advent of Code 2026)"
date = "2026-12-01"
done = true
[[tags]]
tag = "Clojure"
+++

# Advent of Clojure (Advent of Code 2026)

Around a week ago I started learning the Clojure programming language, mostly just to try out functional programming.  I've primarily been following along with Aphyr's [Clojure From the Ground Up](https://aphyr.com/tags/clojure-from-the-ground-up), which is wonderfully written, I'd recommend it.  I hadn't planned for it but [Advent of Code](https://adventofcode.com/2026) started this week and I figured it would be a great chance for some practice, so this document will follow me solving each days challenge in Clojure.  I plan to update this for each of the 12 days of the event, you can view my workspace and code [here](https://github.com/FATCullen/advent2026).

---

## Day 1

Todays challenge involved finding the product of the 3 most and least common integers in a large list.  The first step was reading the raw data into a list in Clojure, which wasn't something I'd done before.  Luckily the next chapter I had to read in Aphyr's guide ([this chapter on logistics](https://aphyr.com/posts/311-clojure-from-the-ground-up-logistics)) covered it, and a quick read gave me what I needed.  To start I wrote small function using basic io to read each line of an input document, parse it to an `int`, and return a list of the results:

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

Todays problem revolved around stepping along a list of repeating colours based on a sequence of moves (for example, the repeating pattern is `roygbvroygbvroyg...` and your sequence of moves might be `ogrb...` starting from the first tile and only moving forwards).  Our job is to find out how far a given sequence of moves will take us.  To start I applied a little preprocessing to the input string to turn the characters into numbers based on their position in the repeating pattern(`r -> 0`, `o -> 1` ... `v -> 5`).  This was all without code, just a quick little `Cmd+F` find and replace.  From there I could reuse my `parse-lines` function from yesterday to read the sequence of moves into a list.  A little recursive function can calculate our answer:

```clojure
(defn day2p1
  ([steps]
    (+ 1 (day2p1 steps 1)))
  ([steps, current] 
    (if (seq steps)
      (+ (+ (mod (- (first steps) current 1) 6) 1) (day2p1 (rest steps) (first steps))) 0)))
```

The `(+ (mod (- (first steps) current 1) 6) 1)` is just a whole bunch of math to calculate the number of steps to move forward based on our `current` position and the next position (`first steps`).  Then we recur with our new position and remaining steps (`rest steps`) and add this to our answer.  If no steps remain we return 0 and end the recursion.  The top single argument version of the function just adds `1` to our result, since we start out on step 1.  Running `(day2p1 (parse-lines "resources/day2p1_processed.txt"))` gets us our answer.  

The second part asks us to re-order our string so that we move as far as possible.  It's pretty easy to see that it would be optimal to have all like colours grouped together, since stepping from any colour to itself always takes 6 moves, the longest possible distance.  Then when we run out of that colour we should step to whatever is right before it, such that we take 5 moves swapping colours.  This means we just need the moves in groups in the order `rvbgyo`.  This is pretty easy, we just define a custom `priority` map for the characters and use that to sort the string with Clojure's built in `sort-by` function.  From there we apply the same preprocessing and function from part 1 to get our answer.

```clojure
(def priority {\r 0, \o 5, \y 4, \g 3, \b 2, \v 1})

(defn day2p2 [file-path] 
  (apply str (sort-by #(get priority % 99) (slurp file-path))))
```