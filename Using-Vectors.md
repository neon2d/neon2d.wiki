# neon2d's Vectors
Currently neon2d's vectors are very limited - not every function is supported.
For example, currently, there is no build in function for normalizing or calculated the dot product,
or bigger than/smaller than operations etc... 
# neon2d.Math
The vectors are accessed by the _neon2d.Math_ namespace (`using neon2d.Math`)

# Vector2i
This is a two dimensional vector with integer components (X and Y are integers).

```c#
Vector2i vector = new Vector2i();
```
This will create an "empty" vector and will set X and Y to 0;

```c#                            
Vector2i vector = new Vector2i(10, 20);
```
This will create a vector with an X component of 10 and a Y component of 20.

# Operators
Currently the only operations that can be performed on _Vector2i_ are _+, -, * and /,
and these can be access through the methods,
```c#
Vector2i.add(Vector2i other);
Vector2i.subtract(Vector2i other);
Vector2i.multiply(Vector2i other);
Vector2i.divide(Vector2i other);
```
For example in order to add two _Vector2i_ objects, the code would be
```c#
Vector2i vectorOne = new Vector2i([X], [Y]);
Vector2i VectorTwo = new Vector2i([X], [Y]);
Vector2i result = vectorOne.add(vectorTwo);
```

## Operator overloads
Vector2i has also overloaded the +, -, * and / operators.
This means that you do not _have_ to use the add, subtract, multiply and divide functions and instead
just use regular operators.
The previous code (using the overloaded operators) would now be

```c#
Vector2i vectorOne = new Vector2i([X], [Y]);
Vector2i VectorTwo = new Vector2i([X], [Y]);
Vector2i result = vectorOne + vector2;    // This would add the two vectors, and store the result in _result_
```

## Printing Vectors
Vector2i has also overloaded the `ToString()` method. This means that you can now use `Vector2i.ToString()` to convert the vector into string form.
For example:
```c#
string vector = new Vector2i(10, 20).ToString(); // vector is now "10, 20"
```
This means that you can print Vector2i objects to the console using `Console.WriteLine` (or `Console.WriteX`).
For example
```c#
Console.WriteLine(new Vector2i(10, 30));
```
Would print out "`10, 30"` 