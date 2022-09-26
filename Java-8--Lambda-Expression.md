1>Lambda expression is a type of function without a name
2> It may or may not have results and parameters
3> It is known as an anonymous function as it does not have type information by itself
4> It is executed on-demand. 
5> It is beneficial in iterating, filtering, and extracting data from a collection.
6>  As lambda expressions are similar to anonymous functions, they can only be applied to the single abstract method of Functional Interface

FunctionalInterface fi = (String name) -> { 
System.out.println("Hello "+name); 
return "Hello "+name; 
}

1. List of Arguments/Params: (String name) 
A list of params is passed in () round brackets. It can have zero or more params. Declaring the type of parameter is optional and can be inferred for the context. 

2. Arrow Token:  -> 
Arrow token is known as the lambda arrow operator. It is used to separate the parameters from the body, or it points the list of arguments to the body. 3. Expression/Body: