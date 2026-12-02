+++
title = "Advent of Clojure (Advent of Code 2026)"
date = "2026-12-01"
done = true
[[tags]]
tag = "Clojure"
+++

# Advent of Clojure (Advent of Code 2026)

Around a week ago I started learning the Clojure programming language, mostly just to try out functional programming.  I've primarily been following along with Aphyr's [Clojure From the Ground Up](https://aphyr.com/tags/clojure-from-the-ground-up), which is wonderfully written, I'd recommend it.  I hadn't planned for it but Advent of Code started this week and I figured it would be a great chance for some practice, so this document will follow me solving each days challenge in Clojure.  I plan to update this for each of the 12 days of the event, you can view my workspace and code [here](https://github.com/FATCullen/advent2026).

---

## Day 1

Todays challenge involved finding the product of the 3 most and least common integers in a large list.  The first step was reading the raw data into a list in Clojure, which wasn't something I'd done before.  Luckily the next chapter I had to read in Aphyr's guide ([this chapter on logistics](https://aphyr.com/posts/311-clojure-from-the-ground-up-logistics)) covered it, and a quick read gave me what I needed.  To start I wrote small function using basic io to read each line of an input document, parse it to an `int`, and return a list of the results:

```clojure
(require '[clojure.java.io :as io])
(defn parse-lines [file-path]
  (with-open [rdr (io/reader file-path)]
    (doall (map #(Integer/parseInt %) (line-seq rdr)))))
```

From here Clojure's built in `frequencies` operator basically gives us the answer, it takes a list and returns a map where the value of any key is the number of times it appeared in the list.  Just running this on the input gives an output where I could eyeball the answers, but a little extra code can automate picking out the top or bottom three entries.  I use `(sort-by val` to sort the map by its values, then the `(take`, `(map key`, and `reduce *` operations take the first 3 elements from the sorted list and multiply their keys, giving us our answer.  

```clojure
(defn day1 [sort] 
  (reduce * (map key (take 3 
    (sort-by val sort 
      (frequencies 
        (parse-lines "resources/day1.txt")))))))
```

Running `(day1 <)` and `(day1 >)` gives us our answers.  This isn't necessarily an efficient implementation but on a data set this small it's acceptable.  It's pretty trivial to implement this in `O(log(n))` which is what this algorithm is, though I believe optimally you could get it down to `O(n)`.