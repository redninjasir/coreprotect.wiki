1. Why is Java called the “Platform Independent Programming Language”?
- Because Java can be run on any platform that has JVM(Java Virtual Machine) without rewritten or recompiled.
2. What is the difference between JDK and JRE?
- JRE is use for execute and Java program but JDK is full feature software development kit which contain JRE, the complier, JavaDoc and Java debugger.
3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?
- Primitive data type that is supported by Java are int, long, char, float, double, byte, short, and boolean.
  Autoboxing is the automatic conversion between primitive data type and their corresponding class made by Java complier 
  and if the conversion goes the other ways, then it called Unboxing. 
4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?
- Static means a variable or method can be accessed without an installation of the class which it's belong
5. Why can’t you access “non-static variables” in the “static” context?
- Because the static variable that is initialized in the class is not yet load to JVM, then Java will complain that instance or method is not yet created.
6. What is a constructor? What does a “default constructor” look like?
- Constructor is method of a class in Java that initializes an object of that type. Default constructor is the consturctor that is create by Java compiler If the programmer does not provide one.
7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?
- The String s1 = new String("CSC105"); will create a new instance of a String object, but String s2 = "CSC105"; may reuse an instance from the string constant pool.
8. What is the difference between the “==” operator and the “equals” method?
- The "==" is a reference comparison operator, but the "equals" is an method to compare the objects.
9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?
-String is immutable, if you try to alter their values, another object will get created,StringBuffer is the string that can 
be change and will be accessed from a single thread, StringBuilder is the string that can be change and can be accessed from multiple thread .
10. What is the difference between the “final” keyword and the “finally” keyword?
- Final is used to apply restriction on class, method and variable, and can't be overridden. Finally is used to place important code, it will be executed whether exception is handled or not.
11. What are Java’s “enum” classes?
- Enum class are day in a week, directions , and seasons.
12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?
- Basic interfaces are set, sorted, navigableset, queue, blockingqueue, transferqueue, and dequeue.