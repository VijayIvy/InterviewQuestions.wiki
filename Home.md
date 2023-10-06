**Welcome to the InterviewQuestions wiki!**
Java:

1. Lamda expression to print highest salary of employee from each dept 

   EMployee - ID,Name, Department, Salary, Gender, Mobile no, EMailID
   Department - ID, Name
   Lis<Dep> deptList = new Arraylist<Dept>();
   Dep dept1 = new Dept("1","IT");
   deptList .add(dept1);
   5 department


  Dept Name : Name Of EMployee : Salary

2.Stream for below
      List<Item> items = Arrays.asList(new Item("apple", 10, new BigDecimal("9.99")),                
            new Item("banana", 20, new BigDecimal("19.99")),                
            new Item("orang", 10, new BigDecimal("29.99")),                
            new Item("watermelon", 10, new BigDecimal("29.99")),                
            new Item("papaya", 20, new BigDecimal("9.99")),                
            new Item("apple", 10, new BigDecimal("9.99")),                
            new Item("banana", 10, new BigDecimal("19.99")),               
            new Item("apple", 20, new BigDecimal("9.99"))        );
     Output:
     {
         papaya=20, banana=30, apple=40, orang=10, watermelon=10
     }

3.InterFace Default methods
   interface MyInterface1{
     public static int num = 100;
     public default void display() {
     System.out.println("display method of MyInterface1");
   }

   interface MyInterface2{
      public static int num = 1000;
      public default void display() {
      System.out.println("display method of MyInterface2");
   }

  public class InterfaceExample implements MyInterface1, MyInterface2{
  public static void main(String args[]) {
      InterfaceExample obj = new InterfaceExample();
      obj.display();
  }


3. Visibility
    class Parent{
       protected static void display(int a, int b){}
    }
    class Child extends Parent{
       public static void display(int x, int y){}
   }
  ** Ans:** Could not reduce the visibility and we can increase that
4.Wrapper class:
   class AutoBoxing{
    public static void main(String[] args) {
    Integer i= null;
    int a = i;
    System.out.println("a"+a);    
    }
  }
   ----------------------------------------------------------------------------------------
  class AutoBoxing{
    public static void main(String[] args) {
    Integer i= 1;
    int a = i;
    System.out.println("a"+a);    
    }
  }


5.Checked/unchecked Exceptions with Examples for Pre-defined and custom exception classes

6. what is ConcurrentHashMap;

7. Is it possible to synchronize HashMap?

8.What do you understand  by auto-configuration in Spring Boot and How to disable a specific auto-configuration class?

9.When to use PUT VS POST in REST? GET? DELETE?

10. SQL query to fetch 3rd highest salary from employee table.

11. Void method how to validate in junits?

12. Mongo DB VS SQL - > Dynamic data save, Elastic search, get faster, give it all info in a row (Stack over flow -Question->answer->Ques->Ans->Like->dislike) all will in a single object If we go for SQL table we need to create table under table

13. Jmeter - Service level testing and end to end , Performance

14. Junits, Method level and class level

15. Agile? Task? Bug? bug fix? log?

16. cloud native application

17. List<String> newList = new ArrayList<String>(); 
    ArrayList<String> newList = new ArrayList<String>(); 
    Difference- Runtime polymorphisam  later we can make it as linkedList 
    Parent parent = new Child()  => Run time Polymor

18 list as final  add? -- we can  modify add  && reassign not possible

19. custom array list not allow duplicate -> create new class and override add method -- this.contains(0bj )



Rest API  , Path parameter ? query parameter ? data in request body  ?
handshake exceptions
marker interface
program is takin 60sec to run but you need to reduce the time to 30 sec
what you can do if it has lots of loops
how to do sync and async calls
flatmap??
Struts

When you deploy your service in docker container in a cloud, what are the different points where security vulnerabilities can occur?
What kind of data you keep in request body and what do you keep in path parameters?
A property like id would be in path parameter or request body?

How do you handle security vulnerabilities in your service?


When you deploy your service in docker container in a cloud, what are the different points where security vulnerabilities can occur?What kind of data you keep in request body and what do you keep in path parameters?A property like id would be in path parameter or request body?How do you handle secu…
When you create a new feature or update an existing one, what are the considerations ? What is your approach?


# Advantages of micro services
# Functional interface purpose
# Performance tuning java  application
# One sample issue  faced in your application and how you overcome that.
# Stream API purpose
# how to maintain the state in react
# how to maintain the transaction in spring boot
# various design pattern in micro services
# Connection pooling in spring boot micro services - HikariCP 