# The Problem

The following procedures

```scheme
(const (range low high)
  (if (< low high) 
        (pair low (range (+ 1 low) high))
      ()
  )
)

(const (sum integers)
  (if (null? integers) 
        0
      (+ (car integers) (sum (cdr integers)))
  )
)
```

are easily compiled into

```llvm
asdfasdf
```
