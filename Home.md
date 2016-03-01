


**Junaid Arshad**
***

**ROLL NO = 40**
***

**MCS  IST**
***

**SMESTER 2ND**
***




**CLASS:**
     A class can be defined as a template/blue print that describes the behaviors/states that object of its type support.

	When we create class in java the first step is keyword class and then name of the class or identifier .

	Next is class body which starts with curly braces {} and between this all things related with that class means their property and method will come here.

EXAMPLE:

Class (name of the class) {

(Here define member of class)

}

**Access level of class:**

Java class has mainly two type of access level:

Default: class objects are accessible only inside the package.

Public: class objects are accessible in code in any package.


A class can contain any of the following variable types.
Local variables: Variables defined inside methods, constructors or blocks are called local variables. The variable will be declared and initialized within the method and the variable will be destroyed when the method has completed.
Class variables: Class variables are variables declared with in a class,                  
outside any method, with the static keyword.








**Constructors:**
When discussing about classes, one of the most important sub topic would be constructors. Every class has a constructor. If we do not explicitly write a constructor for a class the Java compiler builds a default constructor for that class.
Each time a new object is created, at least one constructor will be invoked. The main rule of constructors is that they should have the same name as the class. A class can have more than one constructor.
Example of a constructor is given below:
public class Puppy{
   public Puppy(){
   }

   public Puppy(String name){
      // This constructor has one parameter, name.
   }
}

•	**GETTER:**

Getter get the value of the private variable in the same class and the other class. Returen keyword is use in the getter for returen the value  and the data type of the private variable is allways defined(use).
 
EXAMPLE 


private String myField; //"private" means access to this is restricted

public String getMyField()
{
     //include validation, logic, logging or whatever you like here
    return this.myField;
}

•	**SETTER:**

Setter set the value of the private variable in the same class and the other class.it have no data type for set the private variable.void keyword is use instead the data type.

**EXAMPLE**

public void setMyField(String value)
{
     //include more logic
     this.myField = value;
}



Data type is defined in the brakets and the value that is set .like (string nothing).

•	**Access Modifiers:** 
There are two types of modifiers in java: access modifiers and non-access modifiers.
The access modifiers in java specifies accessibility (scope) of a data member, method, constructor or class.
There are 4 types of java access modifiers:
1.	private
2.	default
3.	protected
4.	public
There are many non-access modifiers such as static, abstract, synchronized, native, volatile, transient etc. Here, we will learn access modifiers.


