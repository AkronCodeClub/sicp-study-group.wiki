This syntax in Project 0 threw me at first:

    (cond ((>= c 2) d)
          ((= c (- d 5)) (+ c d))
          (else (abs (- c d))))

It's a shorter alternative to multiple nested `if/else` statements.

Basically, it's equivalent to:

    if (c is greater than or equal to 2)
        then d
        else
            if (c is equal to (d - 5))
                then (c + d)
                else
                    absolute value of (c - d)

Here's a [related article](http://www.cs.nyu.edu/courses/summer06/G22.2110-001/web/lectures/lec01-scheme.txt). _(the syntax in the linked article is slightly different... different flavor or Scheme?)_