**Functional or SAM interfaces**

1> This is an Interface with only o0ne abstract method
2> This is known as the Single Abstract Method (SAM) interface
3> @FunctionalInterface annotation can also be use to declare a function Interface.
4> It can have default/static/Abstract Method
5> A functional interface cannot extend another interface with abstract methods as it will void the rule of one abstract method per functional interface
6> It can extend other interfaces which do not have any abstract method and only have the default, static, another class is overridden, and normal method

**Default method, and why is it required**

1>A method in the interface that has a predefined body is known as the default method.
2>It uses the keyword default
3>Default methods were introduced in Java 8 to have 'Backward Compatibility.
4>In case a new abstract method is added to the interface, all classes implementing the interface will break and will have to implement the new method. 5> With default methods, there will not be any impact on the interface implementing classes. 
6> Default methods can be overridden if needed in the implementation.

@FunctionalInterface // Annotation is optional 
public interface Foo() { 
// Default Method - Optional can be 0 or more 
public default String HelloWorld() { 
return "Hello World"; 
} 
// Single Abstract Method 
public void bar(); 
}


