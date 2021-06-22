Welcome to the Josephus-problem wiki!
Josephus problem explanation:

https://en.wikipedia.org/wiki/Josephus_problem

https://www.youtube.com/watch?v=uCsD3ZGzMgE&ab_channel=Numberphile

I watched a video on Josephus problem and decided to try and solve it. When I managed to figure out the solution I wanted to try it out in python using this formula (the step in this case is 2, so every second person gets killed) :

w = 1 + 2(n-b)

n - number of people
b - greatest number that is power of 2 and is lesser than n (if n is 17 than b is 16 or if n is 77 than b is 64)
w - place where Josephus should be


I figured, when n(number of people) is a number with a base of 2, the answer (solution) is 1, hence the first if statement.
The rest calculates the place where Josephus should be using the formula that I came up with.


 