# constructors-cpp
Experiment 1: Default Constructor (from p1.cpp)

Aim: To write a C++ program that demonstrates the use of a default constructor for initializing an object's data members based on user input.

Theory: A constructor is a special member function of a class that's automatically called when an object of that class is created. Its primary purpose is to initialize the object's data members. A default constructor is a constructor that takes no arguments. This program uses a default constructor to get a student's roll number, name, and fee from the user as soon as the object is created.

Algorithm:
 * Define a class named student with private data members rno, name, and fee.
 * Declare a public default constructor student() and a public display() method.
 * Define the student() constructor outside the class. In its definition, prompt the user to enter the roll number, name, and fee, and store these values in the corresponding data members.
 * Define the display() method outside the class to print the stored student details.
 * In the main function, create an object s of the student class. The constructor will automatically be called, prompting for input.
 * Call the display() method on the object s to show the details.

Experiment 2: Default Constructor with Inline Input (from p2.cpp)

Aim: To demonstrate a default constructor that directly prompts for and receives user input upon object creation.

Theory: Similar to Experiment 1, this program uses a default constructor to handle object initialization. The key difference is that the constructor's definition is placed inline within the class declaration itself, making it a concise way to handle the input process immediately upon object instantiation.

Algorithm:
 * Define a class named Data with private data members name, roll_no, dept, and batch.
 * Inside the public section of the class, define an inline default constructor Data().
 * Inside the constructor, prompt the user for the name, roll number, department, and batch, storing the input directly into the member variables.
 * Define a display() method to print the object's details.
 * In the main function, create an object d1 of the Data class. This will automatically trigger the constructor and its input prompts.
 * Call the display() method on d1 to show the entered information.
 * 
Experiment 3: Parameterized Constructor (from p3.cpp)

Aim: To write a C++ program that demonstrates a parameterized constructor for an object that compares two numbers.

Theory: A parameterized constructor is a constructor that accepts arguments. This allows an object to be initialized with specific values passed during its creation, rather than relying on user input or default values. The constructor in this program takes two integer arguments and immediately performs a comparison to determine the greater of the two numbers.

Algorithm:
 * Define a class named Num.
 * Declare a public parameterized constructor Num(int c, int d).
 * Inside the constructor's definition, use an if-else statement to compare the two parameters, c and d.
 * Print which of the two numbers is greater.
 * In the main function, create an object n1 of the Num class, passing two integers, 4 and 3, as arguments. The constructor will automatically execute the comparison and print the result.
 * 
Experiment 4: Constructors and Destructors (from p4.cpp)

Aim: To demonstrate the behavior of constructors and destructors and to track the creation and destruction of objects.

Theory: A constructor is called when an object is created, while a destructor is a special member function that's automatically called when an object is destroyed or goes out of scope. Destructors are used to deallocate memory and perform cleanup tasks. This program uses a global counter to show how many objects are created and destroyed as they enter and exit different scopes within the program.

Algorithm:
 * Declare a global integer variable count and initialize it to 0.
 * Define a class named destruct with a public constructor destruct() and a public destructor ~destruct().
 * Inside the constructor, increment the count variable and print the new object count.
 * Inside the destructor, decrement the count variable and print the new object count.
 * In the main function, create three objects: aa, bb, and cc. The constructor will be called three times.
 * Create a new scope using curly braces {}.
 * Inside this new scope, create another object dd.
 * When the program exits the inner scope, the destructor for dd will be called.
 * When the main function ends, the destructors for aa, bb, and cc will be called, in reverse order of their creation.
   
Conclusion
These experiments provide a solid understanding of C++ constructors and destructors. They demonstrate how constructors are essential for object initialization, whether through user input or parameterized values. They also illustrate the automatic calling of destructors for object cleanup, highlighting their role in managing object lifecycles within different program scopes.
