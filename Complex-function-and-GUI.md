**ComplexFunction class**

the class implement the interface "complex_function" and represents a complex function of type y=g(f1(x), f2(x)) by get type of operation, f1 and f2, where both f1, f2 are functions above polynoms, using the Polynom class (or complex functions),  y and x are real numbers and g is an operation: plus, mul, div, max, min, comp (f1(f2(x))). the class also contain the method "f", the function that Calculat y=f(x) above the complex function by giving real number 'x'. in addition, the method "initFromString" creat a new complex function from string.

**Functions_GUI class**

the class implements the interface "functions" , and represents a collection of mathematical functions by using LinkedList.
the class supports writing or reading collection of functions to/from txt file and init a new collection of functions from the file.
the class also supports displaying the functions in a graphical window by the 2 methods-
"drawFunctions" by get width, height, range x, range y and resulution _or_ read these parameters fron json file to open the graphical window by using StdDraw class .
