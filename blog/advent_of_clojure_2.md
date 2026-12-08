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

This is the second week of my Advent of Clojure series (or really the second 6 days because it's a 12 day event).  You can view [the first part](https://fatcullen.com/blog/advent_of_clojure_1.html) for more details but essentially I'm doing Advent of Code in Clojure this to help me learn the language.  You can view my workspace [here](https://github.com/FATCullen/advent2026).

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



---

## Day 9



---

## Day 10



---

## Day 11



---

## Day 12

