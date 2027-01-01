Day 1 -- Java Setup and First Program
Learning journey: Java Programming
Day: 1
Topic: JDK setup, VS Code setup, and first Java program
1. What I did today
- Set up the Java Development Kit (JDK) on my laptop.
- Prepared Visual Studio Code for Java development.
- Created a folder named Day1.
- Created a Java source file named firstcode.java.
- Wrote my first Java program to print Hello World.
2. Tools used
  Tool                                Purpose
  Java Development Kit (JDK)          Provides tools to compile and run
Java programs.

  Visual Studio Code                  Code editor used to write and
manage Java files.
Java support extension in VS Code   Helps with Java language support
and running/debugging programs.
3. My first Java program
package Day1;

public class firstcode {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
Output
Hello World
4. Understanding the code
package Day1;
Declares that the class belongs to the Day1 package. The source file
should be kept in a matching Day1 folder when using this package
structure.
public class firstcode
Declares a class named firstcode. In Java, code is organised inside
classes.
public static void main(String[] args)
This is the main method, which is the starting point when this Java
application is run.
- public -- makes the method accessible to the Java launcher.
- static -- allows the method to be called without creating an
  object of the class.
- void -- means the method does not return a value.
- main -- the method name recognised as the program entry point.
- String[] args -- allows command-line arguments to be passed to the
  program.
System.out.println("Hello World");
Prints Hello World to the console and then moves to the next line.
- System -- a built-in Java class.
- out -- the standard output stream.
- println() -- prints the supplied text followed by a new line.
- "Hello World" -- the text being printed.
Braces and semicolon
- { } mark the beginning and end of the class and method blocks.
- ; ends the print statement.
5. Important beginner notes
- Java is case-sensitive. For example, System and system are
  different.
- The file name should match the public class name, including
  capitalisation. For this example, firstcode.java matches
  public class firstcode.
- Keep the file inside the Day1 folder because the code declares
  package Day1;.
- Save the file before running it.
- Read error messages carefully; they often point to the line that
  needs attention.
6. Folder structure
java Practicals/
└── Day1/
    └── firstcode.java
7. What I learned
By the end of Day 1, I had:
- Prepared my laptop for Java programming.
- Created and saved my first Java source file.
- Understood the basic structure of a Java class and its main
  method.
- Used System.out.println() to display output.
8. Practice for Day 1
Try changing the text inside println() and run the program again.

Practice task: Print these three lines:
My name is Drishti.
I am learning Java.
This is my Day 1.
Example:
package Day1;

public class firstcode {
    public static void main(String[] args) {
        System.out.println("My name is Drishti.");
        System.out.println("I am learning Java.");
        System.out.println("This is my Day 1.");
    }
}
9. Next learning goals
In the next lessons, I plan to learn:
- Variables
- Data types
- Taking input from the user
- Operators
Day 1 completed: JDK setup, VS Code setup, and my first
Hello World program.

Learning Java one day at a time.
