This syntax in Project 0 threw me at first:

    (cond ((>= c 2) d)
          ((= c (- d 5)) (+ c d))
          (else (abs (- c d))))

Basically, it's equivalent to:

    if (c is greater than or equal to 2)
        then d
        else
            if (c is equal to (d - 5))
                then (c + d)
                else
                    absolute value of (c - d)