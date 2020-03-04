## Class
```java
public class ClassName {
    //content
}
```
```java
public class ClassName extends OtherClass {
    //content
}
```
## Methods
```java
public static void doSomething() {
    //content
}
```
## Content of method
```java
public static void doSomething() {
    //do this:
    Object object = new Object();
    object.doSomething();
    //not this:
    new Object().doSomething();
}
```
```java
public static void doSomething() {
    //do this:
    if(hasElement("something")) { 
    //please create private method which check if "something" is an element and return
    }
    //not this:
    if(Object.getSomething().getAsList().contains("something")) {
    }
}
```
## Order of variables and methods in class
```java
public class ClassName {
    
    public static int something = 0; //public static variable
    public int something; //public variable
    private static int something = 0; //private static variable
    private int something; //private variable

    public static void main(String args[]) {
        //main-method
    }

    public static void doSomething() {
        //static method
    }

    public void doSomethingElse() {
        //non-static method
    }

    private static void doSomethingElse() {
        //private static method
    }

    private void doSomethingElse() {
        //private non-static method
    }

    public void setSomething(int something) {
        //setter
    }

    public int getSomething() {
        //getter
    }

}
```