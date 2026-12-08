+++
title = "Advent of Clojure - Week 2"
date = "2026-12-07"
done = true
[[tags]]
tag = "Clojure"
[[tags]]
tag = "Software"
+++

# Advent of Clojure - Week 2

This is the second week of my Advent of Clojure series (or really the second 6 days because it's a 12 day event).  You can view [the first part](https://fatcullen.com/blog/advent_of_clojure_1.html) for more details but essentially I'm doing Advent of Code in Clojure this year to help me learn the language.  You can view my workspace [here](https://github.com/FATCullen/advent2026).

---

## Day 7

Today was really, really bad.  I don't even want to talk about it.  This took me forever, and almost purely because I never payed enough attention in my linear-alg classes.  

This problem today was determining the coordinates of a specific symbol based on a system of equations.  Each equation in the input followed one of 3 rules:

```plaintext
:A is at x y
:A is x y from :B
:A is between :B :C
```

So you either get a direct position, an offset from another position, or that it is exactly between two other positions.  The two parts were just solving for two different symbols, `:SHOVEL` and `:X`, should be simple right? **WRONG!**

My original plan was to start with the symbol we wanted and recursively substitute the pieces that made up its formula with their own definitions until we got down to the base components.  This worked great for `:SHOVEL`, how much harder could `:X` be?

The answer is a lot.  With certain chains of equations (designed maliciously by the evil creators of Advent of Code) this approach yields something like an `O(n!)` runtime, and across hundreds of equations that becomes impossible to bruteforce.  I spent ages on optimizing the pre-processing and refinement of the equations, pre-solving easy symbols, and other tiny optimizations to speed it up.  In the end I did get a bruteforce that would complete in ~1 hour, so I had a solution, but it was horrible.  I can't even show it to you because I became so fed up I deleted it out of frustration.

The 'eureka' moment came from remembering my first year linear algebra course (thanks MATH 115) where they discussed solving systems of linear equations as matrices.  I realized this would let me do this all in `O(n^3)` time based on the number of symbols which is way way better.

So I got to building that out.  I start with parsing the input using `parse-list-lists` from yesterday, slightly modified to parse to keywords rather than ints.  Then for each equation I determined the equation type with a `cond` check and added it as an equation to a set.  For each equation the `:lhs` contains the coefficients on the different symbols and the `:rhs` is their coordinate result:

```clojure 
(defn day7-init [file-path]
  (reduce
    (fn [equations [w x y z]]
      (conj equations
        (cond
          (some? z)
            {:lhs {w 1 z -1} :rhs [(parse-long (name x)) (parse-long (name y))]}
          (some? (parse-long (name x)))
            {:lhs {w 1} :rhs [(parse-long (name x)) (parse-long (name y))]}
          :else
            {:lhs {w 2 x -1 y -1} :rhs [0 0]})))
    #{}
    (parse-list-lists file-path keyword)))
```

Then a few helper functions.  This one adds two equation rows together, such that `result = target + (base * scale)`: 

```clojure
(defn add-rows-scaled [base target scale]
  {:lhs (into {}
          (remove (comp zero? val))
          (merge-with + (:lhs target) (update-vals (:lhs base) #(* % scale))))
   :rhs   (mapv +       (:rhs target) (mapv        #(* % scale) (:rhs base)))})
```

And this one uses that last function to eliminate all instances of a given `sym` in the target `row` by adding/subtracting another `pivot` row:

```clojure
(defn substitute [row sym pivot]
  (if-let [val (get (:lhs row) sym)]
    (add-rows-scaled pivot row (- 0 val))
    row))
```

Now the main function.  This goes through all the equations and picks the shortest one.  Then it selects the first variable in that equation and scales the entire rest of the equation such that the chosen variable has coefficient `1`.  Then we check it against every other equation (and every equation in the `done` pile) and use it to eliminate every other instance of that variable with our `substitute` helper.  Since our equation is now the only place our chosen variable exists we've solved it as much as we can.  We place it in the done pile and then recurse, continuing until we can simplify no further symbols.  In this way we solve one symbol on every pass:

```clojure
(defn day7 [file-path sym]
  (loop [equations (day7-init file-path) done {}]
    (if (seq equations) 
      (let [row (apply min-key (comp count :lhs) equations) 
            equations (disj equations row)
            [sym val] (first (:lhs row))
            scaled-row (add-rows-scaled row {:lhs {} :rhs [0 0]} (/ 1 val))]
          (recur
            (into #{} (comp (map #(substitute % sym scaled-row)) (remove (comp empty? :lhs))) equations)
            (assoc (update-vals done #(substitute % sym scaled-row)) sym scaled-row)))
      (:rhs (done sym)))))
```

Running `(day7 "resources/day7_processed.txt" :X)` gives us our answer.  This is so much faster than my first method it's crazy, it takes under a tenth of a second.  The code is also way nicer too, you really wouldn't want to look at my first method.

---

## Day 8

Compared to yesterday today was a breeze.  The problem involved finding a password inside a string generated from a seed phrase.  We might start with a string like `mrsnwqfb` and then at each step `n` we take the `n` digits starting at index `n` in our current string, and append them to the string in reverse order.  Our passphrase will be at some position `start` in this string and run for `length` digits.  For example:

```plaintext
mrsnwqfb
^       v
mrsnwqfbm
--------------
mrsnwqfb
 ^^      vv
mrsnwqfbmsr
--------------
mrsnwqfb
  ^^^      vvv
mrsnwqfbmsrwns
```

For the first part the password has `start` `1631` and `length` `16`.  This is short enough that we can simply build out the string and check what we find at that location.  All we need is a little recursive function which can grab and append the chars at the correct indices (using a `map` and an inverted `range`) and stop once the string is long enough:

```clojure
(defn day8p1 [init start length]
  (loop [string init index 0 size 1] 
    (if (< (count string) (+ start length))
      (let [x (range index (- index size) -1)]
        (recur (apply str string (map #(get string %) x)) (+ index 2) (inc size)))
      (apply str (map #(nth string %) (range (dec start) (+ (dec start) length)))))))
```

For the second part the length is the same but the `start` is now `100000000001631`.  If we tried to find this like we did in part 1 the string alone would be `100TB`, so this is wildly impractical.  We need a better method.  

The key insight is that the size of each block we add and the index referenced to find each character in the block is very regular.  For example the indices that get appended are: `0 , 2 1 , 4 3 2 , 6 5 4 3 , 8 7 6 5 4 , 10 9 8 7 6 5...`.  You can see that the blocks are of size `1, 2, 3, 4, 5, 6` and each ends in `0, 1, 2, 3, 4, 5`.

Since the block sizes are just the positive integers we know that any given block will end at one of the triangular numbers (numbers of the form `(n * (n + 1)) / 2`) and we know the last digit will be `n - 1`.  This lets us efficiently calculate the index that any given position would be referencing, which will be a much earlier position in our string.  To start we solve for the next largest triangular number, which tells us which block our position `n` lies in:

```clojure 
(defn find-triangular [n]
  (+ 1 (quot (- (math/sqrt (+ 1 (* 8 n))) 1) 2)))
```

Then for any given position we can calculate it's referenced index by adding that triangular number to the offset of our position from the top of it's block.  This moves us to a far earlier part of the string with an identical character.  We loop this until the index is small enough that it would be in our original string, where we can determine the character exactly:

```clojure
(defn reduce-triangular-offset [n max]
  (loop [index n]
    (if (< index max) 
      index
      (let [tri (find-triangular (- index max))] 
        (recur (+ max tri (- (quot (* tri (inc tri)) 2) index 2)))))))
```

For example running this on `100000000001631` (with a `max` of 8) reduces down like this, indcating it has the same char as char `0` in our seed:

```plaintext
100000000001631
26532827
13719
314
42
8
0
```

Then we just run this for every position in the range for our password, map the results to chars in the seed string, and we get have our answer:

```clojure 
(defn day8p2 [init start length]
  (apply str
    (map 
      #(get init (reduce-triangular-offset % (count init))) 
      (range (dec start) (+ (dec start) length)))))
```

---

## Day 9



---

## Day 10



---

## Day 11



---

## Day 12

