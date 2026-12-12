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

Today's challenge was fine, there weren't really any sticking points for me, it was just long and involved a lot of code.  The problem was based on a grid of 'traces' where some spaces are pre-filled, some spaces are blocked off, and some are empty.  We get the rules that every space has exactly 2 connections and that no trace leads to nowhere (meaning a connection must always join to a neighbouring trace).  For example a starting grid might look like this, with `#` as a blockage and `.` as an empty space:

```plaintext 
..........
.│.┌..│...
..│....─..
...└.┌─..┘
└...#...─.
.....─...│
..┐#└..│..
│.........
..││..─.─.
..........
```

With our rules there are some empty spaces in the grid that can only be a single type of tile.  For example the corners only have two valid spaces to connect to, so we can fill them in.  Similarly any tile which has two adjacent tiles connecting to it or two adjacent tiles blocked off can be filled.  Our job for the part 1 is to fill in as much of the grid as we can in this way.  

The first step is to build out the scoring function, which is just an arbitrary way Advent of Code wants the grid converted into a number so it can verify our answer is correct.  You don't really have to worry about this too much, it just assigns a value to each tile on the grid based on its type and position, then sums them all up.  

```clojure
(defn score-board [board]
  (loop [x 0 y 0 score 0]
    (if-let [row (get board y)]
      (if-let [tile (get row x)]
        (let [tile (if (= 1 tile) 0 tile)]
          (recur (inc x) y (+ score (* tile (+ 1 y (* 1000 x))))))
        (recur 0 (inc y) score))
      score)))
```

Then I started defining some basic properties of each tile type.  I had done some pre-processing on the input all the tiles were numbers , meaning they could be read with the `parse-list-digits` input handler from all the way back in day 4.  Then I defined four sets, one for each direction, which each contained all symbols which connected in that direction.  I also made a larger map which related vectors of `true/false` values representing connections to their specific symbol:

```clojure
(def c-below #{2  5  7 })
(def c-above #{2  11 13})
(def c-right #{3  5  11})
(def c-left  #{3  7  13})

; [up,down,left,right]
(def r-block 
 {[true true false false] 2  ; │
  [true false true false] 13 ; ┘
  [true false false true] 11 ; └
  [false true true false] 7  ; ┐
  [false true false true] 5  ; ┌
  [false false true true] 3  ; ─
 })
```

I also wrote a helper which would return the values of each tile adjacent to a position in the grid (such that out of bound positions are blocked off `1`s):

```clojure 
; returns [up,down,left,right]
(defn grab-adjacent [board x y]
  (replace {nil 1} 
      [(get (get board (dec y)) x)
       (get (get board (inc y)) x)
       (get (get board y) (dec x))
       (get (get board y) (inc x))]))
```

Now we can start replacing tiles.  For any given x and y position on the board this function checks which adjacent tiles connect to it and which block it, then returns the correct symbol based on our connection maps:

```clojure
(defn fill-tile [board x y]
  (let [adjacent (grab-adjacent board x y)
        con-map   (mapv contains? [c-below c-above c-right c-left] adjacent)
        block-map (mapv #(or %1 (zero? %2)) con-map adjacent)]
    (or (get r-block con-map) (get r-block block-map))))
```

Then I just run that function on every tile.  This function works its way through the whole grid recursively and at each empty tile checks for a replacement.  If it finds one it fills the tile in and moves the check position back so the next recursion correctly catches any new replacements made possible by the fill.  It does this until it reaches the end of the grid, at which point the grid is as filled in as it can be.

```clojure 
(defn day9p1 [init]
  (loop [board init x 0 y 0]
    (if-let [row (get board y)]
      (if-let [tile (get row x)]
        (if (= tile 0)
          (if-let [replacement (fill-tile board x y)]
            (recur (assoc-in board [y x] replacement) (max 0 (dec x)) (max 0 (dec y)))
            (recur board (inc x) y))
          (recur board (inc x) y))
        (recur board 0 (inc y)))
      board)))
```

Running `(score-board (day9p1 (parse-list-digits "resources/day9_processed.txt")))` gives us our answer.  For our example grid from earlier the output would look like this:

```plaintext 
┌┐┌─.....┐
│││┌..│└..
..││┌┘└─..
...└┘┌─..┘
└..┐#└..─┐
┌..┘┌─.┌┐│
│┌┐#└..│││
│││┌...┘└┘
││││..───┐
└┘└┘└────┘
```

You'll notice that there are still some empty `.` spaces there, but these are all ambiguous.  In each case there are at least two possible symbols that could occupy the position without invalidating others.  

That is at least until we get to part 2, which adds the new rule that the entire grid must be filled in with one continuous loop.  That means if you picked any start point and followed the trace, you'd visit every other tile and end up back at the start, there are no disconnected pieces.  

This gives one easy new check we can add: avoiding placements that would form a closed loop.  Take a look at the top left of our example for instance, the small loop with adjacent ends.  If we placed a `└` under the left end that would force the right end to be a `┘`, forming a small closed loop and invalidating our solution.  This means that tile must be the other possibility, a `│`.  More generally we can say that if the ends of a path are adjacent, they can't connect to each other.  So let's make a check for that.  

First we need a function to follow a path, this one takes a `start` position as a `[y x]` coordinate and a `origin` position, so it knows which way to go at the start (away from `origin`).  Then at each step it finds all adjacent positions, filters out the one it connection to that isn't the last node it was at (to avoid backtracking) and moves to that.  It keeps doing this until it reaches an empty space, meaning it's at the end of the line:

```clojure
(defn follow-path [board start origin]
  (loop [cur start previous origin]
    (let [[y x] cur
          tile (get-in board cur)]
      (if (zero? tile)
        cur
        (let [con-map (mapv #(contains? % tile) [c-above c-below c-left c-right])
              candidates [[(dec y) x] [(inc y) x] [y (dec x)] [y (inc x)]]
              new-pos (first (remove #{previous} 
                (keep (fn [[connected? candidate]] (when connected? candidate))
                (map vector con-map candidates))))]
          (recur new-pos cur))))))
```

Now to actually make new tiles with our loop rule.  This monster of a function handles a lot, the `loop` and `recur` structure is the same as `day9p1`, just running through all `x` and `y` coordinates in the grid.  Then every time it finds an empty tile with a single adjacent node sending a connection into it, it follows the path of that adjacent node to its other end.  If that other end happens to be adjacent to our initial node we know the two can't connect, so we look for a value for our start node given that info and replace it in the grid if we find one:

```clojure 
(defn refine-hamiltonian [init]
  (loop [board init x 0 y 0]
    (if-let [row (get board y)]
      (if-let [tile (get row x)]
        (if (= tile 0)
          (let [adjacent (grab-adjacent board x y)
                con-map (mapv contains? [c-below c-above c-right c-left] adjacent)
                neighbors [[(dec y) x] [(inc y) x] [y (dec x)] [y (inc x)]]
                ending-pos (some identity (map
                  #(when %1 (let [end (follow-path board %2 [y x])]
                    (when (some #{end} neighbors) end)))
                  con-map neighbors))
                ending-index (first (keep-indexed #(when (= %2 ending-pos) %1) neighbors))
                block-map (mapv #(or %1 (zero? %2)) con-map adjacent)
                replacement (when (some? ending-index) 
                  (get r-block (assoc block-map ending-index false)))]
            (if replacement
              (recur (assoc-in board [y x] replacement) (inc x) y)
              (recur board (inc x) y)))
          (recur board (inc x) y))
        (recur board 0 (inc y)))
      board)))
```

Then all our `day9p2` code needs to do is apply both our simple solver from `day9p1` and this loop rule until they stop making changes, like this:

```clojure
(defn day9p2 [file-path]
  (loop [board (parse-list-digits file-path)]
    (let [new-board (refine-hamiltonian (day9p1 board))]
      (if (= board new-board)
        (score-board new-board)
        (recur new-board)))))
```

This wouldn't be able to solve every single possible input grid, in fact it's fairly easy to think of grids it would leave partially empty, but for our input it's enough.  Here's the result on our example grid:

```plaintext
┌┐┌─┐┌┐┌─┐
│││┌┘││└┐│
││││┌┘└─┘│
│└┘└┘┌───┘
└──┐#└───┐
┌──┘┌─┐┌┐│
│┌┐#└┐││││
│││┌┐│└┘└┘
│││││└───┐
└┘└┘└────┘
```

---

## Day 10

Todays challenge was pretty fun, it was a simple path-finding problem with a little twist for part 2.  For input we had a few grids of symbols which were either walkable `.` spaces or blocked off `#` walls.  Each grid also had multiple 'robots' labeled `@` and ending spaces `S`.  For part 1 we just had to find the sum of the shortest set of moves to get each robot to its end space, which is just basic path-finding. Part 2 was trickier, here we were controlling every robot at the same time, and we needed the shortest set of moves that would end with *every* robot on its end space.  This means if one robot went right so did all the others (unless blocked by a wall in which case they stayed still).  An example input with 3 robots might look like this:

```clojure
###################
#@#...#@....#@....#
#.#.#.#.###.#.#####
#...#.#.#.#.#.#...#
#.#####.#.#.#.#.#.#
#....S#...#S#...#S#
###################
```

For a path-finding problem like this where we only need the length of the shortest path and not the path itself we can use a simple breadth fist search (BFS).  This just explores all possible spaces at a certain distance from the origin before moving to the next distance (using a first in first out FIFO queue).  Then once we reach the end point we know it's the earliest we could have reached it, and we return the distance.  

I wanted to solve both parts in one algorithm though, so I had to make the BFS work while tracking multiple points at once.  The first step was making a function that would give me the positions of every robot after a step.  This function takes an array of `[y x]` coordinates, one for each robot, and returns a the four options for their positions after a step (stepping up, down, left, or right):

```clojure 
(defn adjacent-to [positions]
 [(mapv #(vector (inc (first %)) (second %)) positions)
  (mapv #(vector (dec (first %)) (second %)) positions)
  (mapv #(vector (first %) (inc (second %))) positions)
  (mapv #(vector (first %) (dec (second %))) positions)])
```

Then for the BFS itself.  It takes an array of `start` positions and a `target` symbol they need to reach (in this case our `S` symbol).  Then it initializes a clojure `PersistentQueue` which is clojure's built in FIFO structure, as well as a `visited` set to track previous combinations of coordinates (to avoid back-tracking).  Then at each step it take a new position list from the queue as `curr` and removes it from the queue.  It checks if every position in `curr` is an end position, indicating all robots have finished.  If so we have our finished path, and can return the distance we're at!  Otherwise we need to keep walking.  We use `adjacent-to` to find the next positions of our robots after a step in each direction, and also make sure that none of those spaces would be a wall.  If it would, we just say that robot wouldn't move on that step, and reuse its position from `curr`.  Then we filter out any position already in `visited` so we don't back-track.  Each combo of next positions gets added to the back of the queue along with an increased distance, then we recurse:

```clojure
(defn bfs-grid [grid start target]
  (loop [queue (conj clojure.lang.PersistentQueue/EMPTY [start 0])
         visited #{start}]
    (if (empty? queue)
      -1
      (let [[curr dist] (peek queue)
            new-queue (pop queue)]
        (if (every? true? (mapv #(= target (get-in grid %)) curr))
          dist
          (let [new-cells
                (remove visited
                  (mapv (fn [adj] (mapv #(if (= 1 (get-in grid %2)) %1 %2) curr adj))
                        (adjacent-to curr)))]
            (recur 
              (into new-queue (map #(vector % (inc dist)) new-cells))
              (into visited new-cells))))))))
```

Then the part 1 and part 2 functions are simple.  Part 1 just finds every start point, and returns the sum of running the BFS on each individually, while part 2 returns the result of running the search on every start node in the grid at once:

```clojure
(defn day10p1 [file-path]
  (let [grid (parse-list-digits file-path) y 1]
    (loop [x 0 sum 0]
      (if-let [tile (get-in grid [y x])]
        (if (= tile 2)
          (recur (inc x) (+ sum (bfs-grid grid [[y x]] 3)))
          (recur (inc x) sum))
        sum))))

(defn day10p2 [file-path]
  (let [grid (parse-list-digits file-path) y 1]
    (loop [x 0 starts []]
      (if-let [tile (get-in grid [y x])]
        (if (= tile 2)
          (recur (inc x) (conj starts [y x]))
          (recur (inc x) starts))
        (bfs-grid grid starts 3)))))
```

This implementation is nowhere near efficient.  It handles large grids fairly well, but the complexity in terms of start points is `O(2^n)`, so it struggles with even relatively small grids if they have many robots.  Still it's enough for this puzzle and gets us our answers, even if we have to wait a few minutes.  If I wanted to improve it the best way would probably be adding some heuristic to pick the next move to check more efficiently, maybe based on the cumulative distance to the target across all robots.  I really don't want to go to the effort of implementing A* or something similar for this though, so I'm leaving it as is.  

---

## Day 11

Another very long one today, the first part was super simple but then the second part took forever to get a reasonable runtime on.  This problem centered around long series of instructions which formed a simple program.  Every instruction told you to either add or subtract an integer from a variable `acc` (the accumulator), and also let you do the adding or subtracting conditionally, such that it would only run if `acc` was `>` or `<` a given value.  Some examples of instructions might be:

```plaintext
acc = acc + 100
acc = -30 - acc if acc > 40
```

The first step was just to start with the number `2026` in the accumulator register, apply all the instructions in order, and see what the output was.  Given that this was essentially running a program with custom syntax I thought it would be fun to do with a macro.  

The first thing to handle was input parsing. I defined a small function which took a token and used regex expressions to parse it as a integer if it could, and otherwise as a symbol.  Then by using `parse-list-list` from day 6/7 with this as the parsing method I had each instruction as a list of symbols and digits.  

```clojure 
(defn parse-instruction-token [token]
  (if (re-matches #"-?\d+" token)
    (parse-long token)
    (symbol token)))
```

From there I defined a macro which took which took a given instruction, either with or without the `if` clause, and reformatted it to the format clojure expected:

```clojure
(defmacro rearrange-input-p1 
  ([target _eq lhs op rhs _if c-lhs c-op c-rhs]
    `(if (~c-op ~c-lhs ~c-rhs) (~op ~lhs ~rhs) ~target))
  ([target _eq lhs op rhs]
    `(~op ~lhs ~rhs)))
```

Then all that was left to do was loop through and expand the macro on each instruction, then evaluate it with the current value of `acc`, giving us our answer:

```clojure
(defn day11p1 [file-path start]
  (loop [program (parse-list-lists file-path parse-instruction-token) acc start] 
    (if (empty? program)
      acc
      (recur 
        (rest program) 
        (eval (list 'let ['acc acc] 
          (macroexpand (cons 'rearrange-input-p1 (first program)))))))))
```

Part 2 was a lot harder.  It asked us to find the number of possible inputs which when run through the program would produce the output `2026`, essentially the inverse of part 1.  The obvious way to do this is to start at the end of the program and move backwards, doing the inverse of every step.  This is simple enough for basic addition or subtraction operations, but it runs into a problem with `if` clauses.  Consider inverting this instruction with the after value `4`:

```plaintext
acc = acc + 2 if acc < 3
```

If we know acc was `4` afterwards, then there are actually two options for what it was beforehand.  Either it was `2` and it got `2` added to it, or it was `4` and skipped the instruction entirely because it failed the `if`.  Every if check has the potential to double the amount of numbers for our answer.  Given that there are 89 `if`'s in my input that gives an upper bound of `2^89 = 6.19*10^26` numbers, far more than my computer can store.  

So what can we do?  This stumped me for a while, my naive solution was running into `out of memory` fails well before completion so I knew I needed a big speedup, but I couldn't think of an obviously better approach.  The answer it turns out was just storing our result better.  

While looking at the partial solutions from right before my program crashed I noticed many of the answers were in contiguous ranges of numbers (like `4 5 6 7 ...`).  If instead of storing every number individually we just stored the start and end values of ranges as `[min max]` we would drastically cut down on the space our result took up.

I decided to implement this and it turned out to be exactly the optimization I needed. Instead of storing ~150 trillion individual answers, I just had to work with ~150 thousand ranges, a billion times fewer.  

To start I had a few helper function.  This `combine-ranges` function takes our list of ranges and combines any that overlap.  It starts by sorting the ranges and them adding to an empty `result` array recursively.  With each addition it checks for overlaps with the previous range, and if needed merges the two:

```clojure
(defn combine-ranges [ranges]
  (loop [sorted (sort-by first ranges) result []]
    (if-let [curr (first sorted)]
      (if-let [prev (peek result)]
        (if (<= (first curr) (inc (second prev)))
          (recur (rest sorted)
                 (conj (pop result)
                       [(first prev) (max (second prev) (second curr))]))
          (recur (rest sorted) (conj result curr)))
        (recur (rest sorted) [curr]))
      result)))
```

Then this function just helps invert a given operation on a range, determining the type of operation by the position of our `acc` variable:

```clojure
(defn apply-invert-inst [range lhs op rhs]
  (sort (if (= lhs 'acc) 
    (map #(- % rhs) range) 
    (map #(- lhs %) range))))
```

Next two split functions.  These check if an input range would be split up by a given conditional (meaning the conditional falls falls somewhere within the range). If this is the case the conditional gets split up.  This also ends up handling variables getting doubled by `if` clauses in the input, which you'll see later:

```clojure
(defn split-range-before [[low high] op threshold]
  (if (= op '<)
    (when (< low threshold) [low (min high (dec threshold))])
    (when (> high threshold) [(max low (inc threshold)) high])))

(defn split-range-after [[low high] op threshold]
  (if (= op '<)
     (when (>= high threshold) [(max low threshold) high])
     (when (<= low threshold) [low (min high threshold)])))
```

Now for the main function, `invert-instruction`.  This takes our current array of answer ranges, as well as our next instruction, and runs the instruction in reverse.  The bottom case where the instruction has no `if` statement is simple, just apply the inverted addition or subtraction across the results.  The top case with the `if` statement was the tricky one.  

We start by running `apply-invert-inst` on each instruction, and then we check for a split on both the inverse and our original range (filtering out any `nil` values to catch when either isn't relevent).  Then we combine these new ranges together using our previous `combine-ranges` helper.

```clojure
(defn invert-instruction
  ([result _target _eq lhs op rhs _if c-lhs c-op c-rhs]
    (combine-ranges (mapcat 
        #(let [executed (split-range-before (apply-invert-inst % lhs op rhs) c-op c-rhs)
               unchanged (split-range-after % c-op c-rhs)]
          (remove nil? [executed unchanged])) result)))
  ([result _target _eq lhs op rhs]
    (into #{} (map #(apply-invert-inst % lhs op rhs) result))))
```

Then all we need to do is ingest our input, reverse it, and invert every instruction starting from our initial value `2026`.  This function handles that, and also calculates our output by summing the gaps in each range of the result:

```clojure
(defn day11p2 [file-path start]
  (loop [program (reverse (parse-list-lists file-path parse-instruction-token))
         acc [[start start]]]
    (if (empty? program)
      (reduce + (map #(+ 1 (- (second %) (first %))) acc))
      (recur 
        (rest program)
        (apply invert-instruction acc (first program))))))
```

This runs in under a second on my machine, so a pretty significant speedup over my original approach.

---

## Day 12

