# Most Asked Java Interview Questions

A comprehensive guide to the most commonly asked Java interview questions with detailed explanations and code examples.

---

## Table of Contents
1. [Core Java Concepts](#core-java-concepts)
2. [Object-Oriented Programming (OOP)](#object-oriented-programming-oop)
3. [Collections Framework](#collections-framework)
4. [Exception Handling](#exception-handling)
5. [Multithreading & Concurrency](#multithreading--concurrency)
6. [Java Memory Management](#java-memory-management)
7. [String Handling](#string-handling)
8. [Advanced Java Concepts](#advanced-java-concepts)

---

## Core Java Concepts

### 1. What is Java?
**Answer:** Java is a high-level, object-oriented programming language created by Sun Microsystems (now owned by Oracle). It follows the principle "Write Once, Run Anywhere" (WORA) through the Java Virtual Machine (JVM).

**Key Features:**
- Platform Independent
- Object-Oriented
- Secure
- Multithreaded
- Garbage Collection
- Robust Exception Handling

### 2. Difference between JDK, JRE, and JVM?

| Feature | JDK | JRE | JVM |
|---------|-----|-----|-----|
| **Full Form** | Java Development Kit | Java Runtime Environment | Java Virtual Machine |
| **Purpose** | Development | Running | Execution |
| **Contains** | JRE + Tools | JVM + Libraries | Only Runtime |
| **Used By** | Developers | End Users | Both |

### 3. What is the difference between a class and an object?
**Answer:**
- **Class**: A blueprint or template for creating objects. It's a logical entity.
- **Object**: An instance of a class. It's a physical entity.

```java
public class Car {  // This is a Class
    String color;
    String model;
}

Car myCar = new Car();  // myCar is an Object
```

### 4. What are access modifiers in Java?
**Answer:** Access modifiers control the visibility of classes, methods, and variables.

| Modifier | Class | Package | Subclass | World |
|----------|-------|---------|----------|-------|
| public | ✓ | ✓ | ✓ | ✓ |
| protected | ✓ | ✓ | ✓ | ✗ |
| default | ✓ | ✓ | ✗ | ✗ |
| private | ✓ | ✗ | ✗ | ✗ |

### 5. What is the difference between static and non-static variables?

```java
public class StaticExample {
    static int staticVar = 10;      // Shared across all instances
    int nonStaticVar = 20;          // Unique to each instance
    
    public static void main(String[] args) {
        StaticExample obj1 = new StaticExample();
        StaticExample obj2 = new StaticExample();
        
        obj1.staticVar = 100;
        System.out.println(obj2.staticVar);  // Output: 100 (shared)
        
        obj1.nonStaticVar = 100;
        System.out.println(obj2.nonStaticVar);  // Output: 20 (separate)
    }
}
```

---

## Object-Oriented Programming (OOP)

### 6. What are the four pillars of OOP?

#### a) Encapsulation
Bundling data and methods together while hiding internal details.

```java
public class Student {
    private String name;
    private int age;
    
    public String getName() {
        return name;
    }
    
    public void setName(String name) {
        this.name = name;
    }
}
```

#### b) Inheritance
A class inheriting properties and methods from another class.

```java
class Animal {
    void eat() {
        System.out.println("Eating...");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Barking...");
    }
}
```

#### c) Polymorphism
Objects can take multiple forms. Two types:
- **Compile-time (Method Overloading)**
- **Runtime (Method Overriding)**

```java
// Method Overloading (Compile-time)
class Calculator {
    public int add(int a, int b) {
        return a + b;
    }
    
    public double add(double a, double b) {
        return a + b;
    }
}

// Method Overriding (Runtime)
class Animal {
    public void sound() {
        System.out.println("Some sound");
    }
}

class Cat extends Animal {
    @Override
    public void sound() {
        System.out.println("Meow");
    }
}
```

#### d) Abstraction
Hiding implementation details and showing only essential features.

```java
abstract class Vehicle {
    abstract void start();
    
    public void stop() {
        System.out.println("Vehicle stopped");
    }
}

class Car extends Vehicle {
    @Override
    void start() {
        System.out.println("Car started");
    }
}
```

### 7. What is the difference between abstract class and interface?

| Feature | Abstract Class | Interface |
|---------|----------------|-----------|
| **Methods** | Both abstract and concrete | Only abstract (before Java 8) |
| **Variables** | Any access modifier | Only public static final |
| **Inheritance** | Single inheritance | Multiple inheritance |
| **Constructor** | Can have constructor | Cannot have constructor |
| **Keyword** | abstract | interface |

### 8. What is the difference between == and equals()?

```java
String str1 = "Hello";
String str2 = "Hello";
String str3 = new String("Hello");

System.out.println(str1 == str2);        // true (same reference)
System.out.println(str1 == str3);        // false (different reference)
System.out.println(str1.equals(str3));   // true (same value)
```

- **==**: Compares object references
- **equals()**: Compares object values

### 9. What is the super keyword?

```java
class Parent {
    void display() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {
    @Override
    void display() {
        super.display();  // Calls parent method
        System.out.println("Child method");
    }
}
```

---

## Collections Framework

### 10. What is the Collections Framework?
**Answer:** A unified architecture for representing and manipulating collections of objects.

### 11. Difference between List, Set, and Map?

| Feature | List | Set | Map |
|---------|------|-----|-----|
| **Order** | Ordered | Unordered | Key-Value pairs |
| **Duplicates** | Allowed | Not allowed | Keys are unique |
| **Access** | By index | No index access | By key |
| **Implementations** | ArrayList, LinkedList | HashSet, TreeSet | HashMap, TreeMap |

### 12. What is the difference between ArrayList and LinkedList?

```java
// ArrayList: Better for random access
// O(1) access time, O(n) insertion/deletion

// LinkedList: Better for insertion/deletion
// O(n) access time, O(1) insertion/deletion at ends

ArrayList<Integer> arrayList = new ArrayList<>();
LinkedList<Integer> linkedList = new LinkedList<>();
```

### 13. What is HashMap and how does it work?

```java
HashMap<String, Integer> map = new HashMap<>();
map.put("John", 25);
map.put("Jane", 30);

System.out.println(map.get("John"));  // Output: 25
System.out.println(map.containsKey("John"));  // Output: true
```

**Key Points:**
- Uses hash function to store key-value pairs
- Allows null keys and values
- Not synchronized (use ConcurrentHashMap for thread safety)
- Time complexity: O(1) for get, put, remove

### 14. What is the difference between HashSet and TreeSet?

| Feature | HashSet | TreeSet |
|---------|---------|---------|
| **Order** | No order | Sorted |
| **Time Complexity** | O(1) | O(log n) |
| **Null Values** | Allowed | Not allowed |
| **Thread Safety** | Not synchronized | Not synchronized |

---

## Exception Handling

### 15. What is an Exception?
**Answer:** An exception is an unexpected event or error that occurs during program execution that disrupts the normal flow.

### 16. Difference between Checked and Unchecked Exceptions?

```java
// Checked Exception: Must be caught or declared
try {
    FileReader fr = new FileReader("file.txt");  // IOException
} catch (IOException e) {
    e.printStackTrace();
}

// Unchecked Exception: RuntimeException, no need to catch
int[] arr = new int[5];
System.out.println(arr[10]);  // ArrayIndexOutOfBoundsException
```

| Feature | Checked | Unchecked |
|---------|---------|-----------|
| **Parent Class** | Exception | RuntimeException |
| **Handling** | Must be caught | Optional |
| **Check Time** | Compile time | Runtime |
| **Examples** | IOException, SQLException | NullPointerException, ArrayIndexOutOfBoundsException |

### 17. What is the finally block?

```java
try {
    int result = 10 / 0;  // Exception thrown
} catch (ArithmeticException e) {
    System.out.println("Cannot divide by zero");
} finally {
    System.out.println("This always executes");  // Output: This always executes
}
```

### 18. What is try-with-resources?

```java
// Automatically closes the resource
try (FileReader fr = new FileReader("file.txt")) {
    // Read file
} catch (IOException e) {
    e.printStackTrace();
}
// FileReader is automatically closed
```

---

## Multithreading & Concurrency

### 19. What is a Thread?
**Answer:** A thread is the smallest unit of execution within a process. Java supports multithreading.

### 20. How to create a Thread?

```java
// Method 1: Extend Thread class
class MyThread extends Thread {
    public void run() {
        System.out.println("Thread is running");
    }
}

MyThread thread = new MyThread();
thread.start();

// Method 2: Implement Runnable interface (Preferred)
class MyRunnable implements Runnable {
    public void run() {
        System.out.println("Thread is running");
    }
}

Thread thread = new Thread(new MyRunnable());
thread.start();
```

### 21. What is the difference between Thread.start() and Thread.run()?

```java
Thread thread = new Thread(() -> System.out.println("Hello"));

thread.start();  // Correct: Creates new thread
thread.run();    // Wrong: Executes in current thread
```

- **start()**: Creates a new thread and calls run() in that thread
- **run()**: Executes run() in the current thread

### 22. What is synchronization in Java?

```java
public class Counter {
    private int count = 0;
    
    // Synchronized method
    public synchronized void increment() {
        count++;
    }
    
    // Synchronized block
    public void decrement() {
        synchronized(this) {
            count--;
        }
    }
}
```

**Answer:** Synchronization prevents multiple threads from accessing the same resource simultaneously.

### 23. What is a Deadlock?
**Answer:** A situation where two or more threads are blocked forever, waiting for each other.

```java
class Deadlock {
    static Object lock1 = new Object();
    static Object lock2 = new Object();
    
    static void method1() {
        synchronized(lock1) {
            System.out.println("Method 1: Holding lock1");
            synchronized(lock2) {
                System.out.println("Method 1: Holding lock2");
            }
        }
    }
    
    static void method2() {
        synchronized(lock2) {
            System.out.println("Method 2: Holding lock2");
            synchronized(lock1) {
                System.out.println("Method 2: Holding lock1");
            }
        }
    }
}
```

---

## Java Memory Management

### 24. What is Garbage Collection?
**Answer:** Automatic memory management that frees up memory by removing unreferenced objects.

```java
String str = new String("Hello");
str = null;  // Object becomes eligible for garbage collection
System.gc();  // Requests garbage collection (not guaranteed)
```

### 25. What are the different types of references in Java?

```java
// Strong Reference
String str = new String("Hello");

// Weak Reference
WeakReference<String> weakRef = new WeakReference<>(str);

// Soft Reference
SoftReference<String> softRef = new SoftReference<>(str);

// Phantom Reference
PhantomReference<String> phantomRef = new PhantomReference<>(str, queue);
```

---

## String Handling

### 26. What is the difference between String, StringBuilder, and StringBuffer?

| Feature | String | StringBuilder | StringBuffer |
|---------|--------|---------------|--------------|
| **Mutability** | Immutable | Mutable | Mutable |
| **Thread Safety** | Thread safe | Not thread safe | Thread safe |
| **Performance** | Slow | Fast | Medium |
| **Use Case** | Frequent reads | Frequent modifications | Multithreading |

```java
String str = "Hello";
str = str + " World";  // Creates new object

StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");   // Modifies same object

StringBuffer sbf = new StringBuffer("Hello");
sbf.append(" World");  // Thread-safe modification
```

### 27. What is String immutability?

```java
String str1 = "Hello";
String str2 = "Hello";
System.out.println(str1 == str2);  // true (same reference in String pool)

String str3 = new String("Hello");
System.out.println(str1 == str3);  // false (different reference)
```

**Answer:** Once a String is created, it cannot be changed. Any modification creates a new String object.

---

## Advanced Java Concepts

### 28. What is a Lambda Expression?

```java
// Traditional way
Runnable r1 = new Runnable() {
    public void run() {
        System.out.println("Hello");
    }
};

// Lambda expression (Java 8+)
Runnable r2 = () -> System.out.println("Hello");

// With parameters
(a, b) -> a + b

// With return statement
(a, b) -> {
    int result = a + b;
    return result;
}
```

### 29. What is a Stream?

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// Filter, map, and collect
List<Integer> evenNumbers = numbers.stream()
    .filter(n -> n % 2 == 0)
    .map(n -> n * n)
    .collect(Collectors.toList());

System.out.println(evenNumbers);  // Output: [4, 16]
```

**Answer:** Streams provide a functional approach to process collections of objects in a declarative way (Java 8+).

### 30. What is the Optional class?

```java
String str = "Hello";

Optional<String> optional = Optional.of(str);

// Check if value is present
if (optional.isPresent()) {
    System.out.println(optional.get());
}

// Alternative with orElse
System.out.println(optional.orElse("Default"));

// Lambda with ifPresent
optional.ifPresent(s -> System.out.println(s));
```

### 31. What is a Functional Interface?

```java
@FunctionalInterface
public interface MyFunctionalInterface {
    void method();
    // Only one abstract method allowed
}

// Can use lambda expression
MyFunctionalInterface mfi = () -> System.out.println("Hello");
```

**Answer:** An interface with exactly one abstract method. Can use lambda expressions for implementation.

### 32. What is the difference between abstract class and concrete class?

```java
// Abstract class: Cannot be instantiated
abstract class AbstractClass {
    abstract void abstractMethod();
}

// Concrete class: Can be instantiated
class ConcreteClass extends AbstractClass {
    @Override
    void abstractMethod() {
        System.out.println("Implementation");
    }
}

ConcreteClass obj = new ConcreteClass();  // Valid
```

### 33. What is Serialization?

```java
import java.io.*;

class Person implements Serializable {
    private static final long serialVersionUID = 1L;
    String name;
    int age;
}

// Serialization
try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("person.ser"))) {
    Person person = new Person();
    oos.writeObject(person);
}

// Deserialization
try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream("person.ser"))) {
    Person person = (Person) ois.readObject();
}
```

### 34. What is Reflection?

```java
import java.lang.reflect.*;

public class ReflectionExample {
    public static void main(String[] args) throws Exception {
        Class<?> cls = Class.forName("java.lang.String");
        
        // Get all methods
        Method[] methods = cls.getDeclaredMethods();
        
        // Get all fields
        Field[] fields = cls.getDeclaredFields();
        
        // Create instance using reflection
        Constructor<?> constructor = cls.getDeclaredConstructor(String.class);
        Object obj = constructor.newInstance("Hello");
    }
}
```

---

## Bonus Questions

### 35. What is Enum in Java?

```java
enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}

enum Color {
    RED(255, 0, 0),
    GREEN(0, 255, 0),
    BLUE(0, 0, 255);
    
    int r, g, b;
    
    Color(int r, int g, int b) {
        this.r = r;
        this.g = g;
        this.b = b;
    }
}
```

### 36. What is the difference between final, finally, and finalize?

| Keyword | Purpose | Use Case |
|---------|---------|----------|
| **final** | Modifier to restrict modification | Classes, methods, variables |
| **finally** | Block that always executes | Exception handling |
| **finalize()** | Method called by garbage collector | Resource cleanup (Deprecated in Java 9+) |

### 37. What is a package in Java?

```java
// Defining a package
package com.example.myapp;

public class MyClass {
    // Code here
}

// Importing from a package
import com.example.myapp.MyClass;
import java.util.*;
```

**Answer:** A package is a namespace for organizing classes and interfaces.

---

## Conclusion

This guide covers the most frequently asked Java interview questions. Master these concepts to excel in Java interviews!

---

**Last Updated:** 2026-06-08
**Maintained by:** sanjurao
