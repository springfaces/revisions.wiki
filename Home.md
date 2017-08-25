Declaration and Access Modifiers

 java source file structure 
 class modifiers
 member modifiers 
 interfaces

*  A java program can contain no of class but  at most one class can be declared as the public class the name of the program  and name of public class should match otherwise we will get compiletime error
 
   * If there is no public class inside your source code then its fine to assign any name to source file

   * If the class A is public and the program name is B.java then we will get compiletime error 
       ce: class B is public should be declared in a file named B.java 
 
   * If we declared Both A and B as public name of the program is B.java then we will get compile time error
   
  
Note: It is highly recommended to take one class per source file and name of the file and that classname must be matched this approach improves readability of the code.

 # import statement
         * if use any class with improper import or missing import statement compile will throw an error
            * error : cannot find the symbol
                1. location : class Test!
             
         * we can resolve the import problem by using fully qualified name 
               * java.util
         * The main problem of using fully qualified name is every time it increases the length of the code and leads to 
           bad code readability
         * We can replace fully qualified name with import statement.
                  * import java.util.ArrayList;

         * Whenever we are using fully qualified name its recommended to use fully qualified name hence it improves 
           readability and reduces length of the code
         
  
case 1:  

     * Type of import statements:
          * There are 2 types of import statements 
                  1. Explicit import 
                  2. Implicit import 

     # Explicit Import 
            * The import statement where you specify till the class name 
                    ex: import java.util.ArrayList;
            * This type of import is highly recommended to use because it improves the readability of the code
            * Best Suitable for any indetail specific  class location.

     # Implicit import 
            * The import statement where you specify the base name of the package followed by .*; 
                          ex: import java.util.*;
           * It is never recommended to use this type of import because it reduces the code readability 

            * Best suitable if you are not aware of the classes in an API

Case 2: Difference between #inlcude and import statement

   * In c language all the specified header files will be loaded at the time of include statement only irrespective of whether we are using those headrfiles or not. Hence this is static
   * But in case of java language import statement no .class file will be loaded at the time of import statement, in the 
      next line of code when ever we are using a class at that time only corresponding .class file will be loaded. This 
     type of loading is called dynamic loading or bad on demand or load on fly or lazy loading.

Case 3: Which of the following statement are valid 
      import java.util; 
      import java.util.AL.*;
      import java.util.*; -  ture
      import java.utoil.A;
          
Case 4: Consider the code class MyRemoteObject extends java.rmi.UnicasteRemoteObject {   }
    in the above program the code compiles fine even though we are not using import statement because we used fully qualifiedName.
    👍  whenever we are using fully qualified name its not required to use import statement 
        whenever we are using import statement its not required to use fully qualified name

Case 5:  import java.util.*;
         import java.sql.*;

           Date d = new Date();
      above statement leads to compile time error saying reference to date is ambiguous


Case 6: 
     Order of preference is give in the below order 
             * Explicit class import 
             * Classes present in current working directory 
            * implicit class import

        * while resolving class names compiler will always gives the precedence to above order


Case 7: When ever we are importing the package all the packages and interfaces are available to the imported class 
    
      Ex: to use the Pattern class below import statement are valid 
  
                             * import java.util.regex.Patter; 
                             * import java.util.regex.*;

Case 8: Which of the following 2 packages are not required to import  
        java.lang package and default package(current working directory) 


Case 9: Import statement is totally compiletime issue if no of import increase the compiletime will be increased automatically but there is no effect on execution


 
 



# Static Imports


         