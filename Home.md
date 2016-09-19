# Welcome to the Learning Java wiki!

**NOTE**: This wiki is developed for installing java JDK 8 and eclipse neon on an OS X operating system  

* Site Map
    * Instalation
        * [Java JDK 8](#java-jdk-8)
        * [Eclipse Neon](#eclipse-neon)
    * Labs 
        * [1: Creating a new project](#creating-a-new-java-project): 
            * [creating a new hello world project](#creating-a-new-hello-world-project)
            * [hello world!](#hello-world)
        * [2: message dialog boxes](#message-dialog-boxes)
            * [ERROR MESSAGE](#error-message-dialog-box)
            * [OUTPUT MESSAGE](#output-message-box)
            * [INPUT MESSAGE](#input-message-box)
            * [PLAYING WITH MESSAGE BOXES, STRINGS and BASIC ARITHMETICS](#playing-with-message-boxes-and-strings-and-basic-arithmetics)
        * [3: Exceptions](#exceptions)
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />

## instalation
## java jdk 8
* Download Java JDK 8 at:
    * http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* Installation steps at:
    * https://docs.oracle.com/javase/8/docs/technotes/guides/install/mac_jdk.html#CHDBADCG

<br \> 

## eclipse neon
* Download at:
    * https://www.eclipse.org/downloads/
* Installation of Eclipse:
    * After downloaded eclipse you will run the app and it will give you a set of choices of what eclipse IDE you want to install
    * ![](https://github.com/balart40/learning_java/blob/master/images/installer.png)
    * After selecting the IDE that suits best for you the installation progress bar will prompt as shown below
    * ![](https://github.com/balart40/learning_java/blob/master/images/install_progress.png)
    * After that it will request you for a workspace directory, choose a convenient one
    * ![](https://github.com/balart40/learning_java/blob/master/images/workspace.png)
    * After that get rid of the welcome/tips message and you should see the IDE of Eclipse with nothing
    * ![](https://github.com/balart40/learning_java/blob/master/images/eclipse_ide_raw_noting.png)
<br />

## creating a new java project
## creating a new hello world project
* Creating a new project: Hello World!
    * First click in File->New->Project
    * ![](https://github.com/balart40/learning_java/blob/master/images/creating_new_java_project.png)
    * Then select the type of project, in this case java
    * ![](https://github.com/balart40/learning_java/blob/master/images/defining_project.png)
    * Then configure the project as shown below
    * ![](https://github.com/balart40/learning_java/blob/master/images/defining_javaproject.png)
    * After clicking finish you should have the project template created
    * ![](https://github.com/balart40/learning_java/blob/master/images/project_created_raw.png)
<br />

## hello world
* Creating a hello world class
    * Now for our first program we will need to create a class therefore
    * Click on File->New->Class
    * ![](https://github.com/balart40/learning_java/blob/master/images/create_a_new_class.png)
    * Configure the class as shown below
    * ![](https://github.com/balart40/learning_java/blob/master/images/defining_new_class.png)
    * And now a code template will be generated now we only need to add the following line in the main code
    * You can find the source code in the git repo at: [here](https://github.com/balart40/learning_java/blob/master/basics/hello_world.java)
```java
System.out.println("Hellow World take me to your leader, you base belong to us");
```
* Which should see like this
    * ![](https://github.com/balart40/learning_java/blob/master/images/line_coded.png)
    * Click on the run icon
    * ![](https://github.com/balart40/learning_java/blob/master/images/run_icon.png)
    * A messsage will prompt click ok
    * ![](https://github.com/balart40/learning_java/blob/master/images/message_run.png)
    * Finally you will see at the bottom java console your program run results 
    * ![](https://github.com/balart40/learning_java/blob/master/images/program_ran.png)
<br \>

## message dialog boxes
* You require to import the following library
```javaç
import javax.swing.JOptionPane;
```
* The syntax is decribe as shown below
   * JOptionPane.showMessageDialog( component, menssage, title, message_type);
   * Where
       * component: visual component, or null
       * message: string
       * title: string that will appear at the title of the dialog message box
       * message_type: int
           * Values varies as follows:
               * -1: PLAIN_MESSAGE 
               *  0: ERROR_MESSAGE
               *  1: INFORMATION_MESSAGE
               *  2: WARNING_MESSAGE
               *  3: QUESTION_MESSAGE
<br \>

## error message dialog box
* We will provide you the code, and basic instruction to create a error message dialog box
    * Below an example that can be found also in the github repo [here](https://github.com/balart40/learning_java/blob/master/basics/dialog_message_box.java)
    * Create a class then in the main code provide the following code
```java
import javax.swing.JOptionPane;
public class MessageDialog {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		// Arguments description
		// First
		//     Component: Visual Component can be left in Null  
		//     message: string
		//     title:   string this goes in the dialog box title
		//     message_type: int 
		//         -1: PLAIN_MESSAGE     
		//          0: ERROR_MESSAGE
		//          1: INFORMATION_MESSAGE
		//          2: WARNING_MESSAGE
		//          3: QUESTION_MESSAGE
		// the fourth parameter could be let as 0 as well
		JOptionPane.showMessageDialog(null, "División entre cero", "Error aritmético", JOptionPane.ERROR_MESSAGE);
	}

}
```

* After running the class code you should get something as shown below
    * ![](https://github.com/balart40/learning_java/blob/master/images/arithmetic_error.png)
<br \>

## output message box
* We will provide you the code, and basic instruction to create a error message dialog box
    * Below an example that can be found also in the github repo [here](https://github.com/balart40/learning_java/blob/master/basics/output_dialog_box.java)
    * Create a class and add the following code
```java
import javax.swing.JOptionPane;

public class OutputDialogBox {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		// Arguments description
		// First
		//     Component: Visual Component can be left in Null  
		//     message: string
		//     title:   string this goes in the dialog box title
		//     message_type: int 
		//         -1: PLAIN_MESSAGE     
		//          0: ERROR_MESSAGE
		//          1: INFORMATION_MESSAGE
		//          2: WARNING_MESSAGE
		//          3: QUESTION_MESSAGE
		// the fourth parameter could be let as 0 as well
		double PI = 3.1416;
		double radius = 9.5;
		String message = "Radius = " + radius + "\n" + "Area = "+ (PI * radius * radius);
		JOptionPane.showMessageDialog(null, message, "Error aritmético", JOptionPane.ERROR_MESSAGE);
	}

}
```
* After running the class code you should get something as shown below
    * ![](https://github.com/balart40/learning_java/blob/master/images/output_message.png)
<br \>

## input message box
* We will provide you the code, and basic instruction to create an input message dialog box
    * Below an example that can be found also in the github repo [here](https://github.com/balart40/learning_java/blob/master/basics/input_message_box.java)
    * TO know more about the input message box you can go to the link shown below
        * https://docs.oracle.com/javase/7/docs/api/javax/swing/JOptionPane.html
    * Create a class and add the following code
```java
import javax.swing.JOptionPane;

public class InputDialogBox {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		// Arguments description
		// First
		//     Component: Visual Component can be left in Null  
		//     message: string
		//     title:   string this goes in the dialog box title
		//     message_type: int 
		//         -1: PLAIN_MESSAGE     
		//          0: ERROR_MESSAGE
		//          1: INFORMATION_MESSAGE
		//          2: WARNING_MESSAGE
		//          3: QUESTION_MESSAGE
		// the fourth parameter could be let as 0 as well
		String name = JOptionPane.showInputDialog(null,"Provide your name:", "input required",-1);
		JOptionPane.showMessageDialog(null, "the name provided was"+name, "INPUT RESULT", 1);
	}

}
```
* If everything ran you will be prompted with two windows one requesting your input and the other showing the input provided
    * ![](https://github.com/balart40/learning_java/blob/master/images/input_message_box.png)
    * ![](https://github.com/balart40/learning_java/blob/master/images/output_of_input_messagebox.png)
<br \>

## playing with message boxes and strings and basic arithmetics
* We will provide you the code, and basic instruction to create an input message dialog box
    * Below an example that can be found also in the github repo [here](https://github.com/balart40/learning_java/blob/master/basics/practice_one.java)
    * Create a class and add the following code
```java
import javax.swing.JOptionPane;

public class PracticeOne {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		// Arguments description
		// First
		//     Component: Visual Component can be left in Null  
		//     message: string
		//     title:   string this goes in the dialog box title
		//     message_type: int 
		//         -1: PLAIN_MESSAGE     
		//          0: ERROR_MESSAGE
		//          1: INFORMATION_MESSAGE
		//          2: WARNING_MESSAGE
		//          3: QUESTION_MESSAGE
		// the fourth parameter could be let as 0 as well
		String name = JOptionPane.showInputDialog(null,"Provide your name:", "input required",-1);
		
		JOptionPane.showMessageDialog(null, "the name provided in upper case is " +name.toUpperCase()+"\nthe name provided in lower case is "+name.toLowerCase(), "INPUT RESULT", 1);
		
		String year = JOptionPane.showInputDialog(null,"Provide your year of birth: ", "input required",-1);
		int yearint = Integer.parseInt(year);
				
		JOptionPane.showMessageDialog(null, "you could have "+(2016-yearint)+" or "+(2016-yearint-1)+" years", "INPUT RESULT", 1);
	}

}
```
* If everything ran you will be prompted with two windows one requesting your input and the other showing the input provided
    * ![](https://github.com/balart40/learning_java/blob/master/images/input_box_practice_one.png)
    * ![](https://github.com/balart40/learning_java/blob/master/images/output_box_practice_one.png)
    * ![](https://github.com/balart40/learning_java/blob/master/images/input_year_practice_one.png)
    * ![](https://github.com/balart40/learning_java/blob/master/images/output_year_practice_one.png)
<br \>

## exceptions
* Exception are derived from the class throwable
    * Detailed Exception wiki [here](https://github.com/balart40/learning_java/wiki/exceptions)
    *![](https://github.com/balart40/learning_java/blob/master/images/exceptions-throwable.gif)
    * You can find an example of an exception handler at: [here](https://github.com/balart40/learning_java/blob/master/basics/exceptionhandler.java)
    * In this example we included a way to see the whole inheritance from which the exception came from
    * that is you will be able to know from what type exception class the exception came from
    * You can also can fin the code below 
```java
public class ExceptionHandlerPractice {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		String estaturaStr ="1.89m";
		// taken from http://stackoverflow.com/questions/7586305/how-to-know-which-exception-is-thrown
		try {
			float estatura = Float.parseFloat(estaturaStr);
			} catch (RuntimeException estatura){
			   System.out.println(estatura.getClass().getName());
			   // taken from http://stackoverflow.com/questions/5679254/all-super-classes-of-a-class
			   System.out.println("Getting all supper classes\n");
			   Class C = estatura.getClass();
			   while (C!=null){
				   System.out.println(C.getName());
				   C = C.getSuperclass();
			   }
			}
	}

}
```
* The result should throw something in the console as shown below:
    * ![](https://github.com/balart40/learning_java/blob/master/images/exception_inheritance.png)