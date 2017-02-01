# RobDev, a framework to create robot behaviors

###  1. Introduction

RodDev is a Java framework allowing anyone to create basic robot behaviors.  The framework has been created as part of the student project "Rob".

To download the latest version of the framework [click here!](https://github.com/RoboboUPMC2016/RobDev/raw/master/dist/RobDev.jar)


###  2. Creating a Behavior

Since RobDev is a Java framework, we recommend usage of a IDE as [Eclipse](https://eclipse.org/downloads/) although a simple text editor can be sufficient.
A behavior is actually a basic Java class contained in a single file. This file **must** follow conventions below:
* File name follows the pattern *.java
* The main class implements interface robdev.Behavior

Basically a behavior follows this template:

```java
import robdev.*;

public class MyBehavior implements Behavior {
	

	public void run(Actions actions) {
		...
	}

}
```

###  4. Handling Events Using "When" Instruction
###  5. Testing a Behavior
###  6. Using Java Features in Behaviors