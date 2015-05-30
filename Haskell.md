>Prelude> let { my_drop 0 list = list; my_drop n (x:xs) = my_drop (n-1) xs }
>
>Prelude> my_drop 3 [1..9]
>
>[4,5,6,7,8,9]
>