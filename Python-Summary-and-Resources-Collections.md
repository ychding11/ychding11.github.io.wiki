- function `map(func, seq)`  The first argument func is the name of a function and the second a sequence (e.g. a list) seq. map() applies the function func to all the elements of the sequence seq. It returns a new list with the elements changed by func.

- The function `filter(function, list)` offers an elegant way to filter out all the elements of a list, for which the function function returns True. 

- The function` reduce(func, seq)` continually applies the function func() to the sequence seq. It returns a single value. 

- The general syntax of a lambda function is quite simple: `lambda argument_list: expression`. The argument list consists of a comma separated list of arguments and the expression is an arithmetic expression using these arguments. You can assign the function to a variable to give it a name. 

- a namespace for globals and for locals
- code object
- frame object
- thread state
- https://tech.blog.aknin.name/category/my-projects/pythons-innards/page/1/
## reference
- [Lambda, filter, reduce and map](https://www.python-course.eu/lambda.php)

- javascript have two execute context: global execute context, function execute context.  there is always an execute context when running javascript.  execute context maintains lots of information to track the execute of the javascript code. these information maybe be visited by user.
- the meaning of keyword this is complicated in [javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
https://stackoverflow.com/questions/9015836/why-doesnt-javascript-need-a-main-function