# RobDev, framework user guide

## **Summary**
###  1. Introduction
###  2. Downloading RobDev
###  3. Creating a Behavior
###  4. Handling Events Using "When" Instruction
###  5. Testing a Behavior
###  6. Using Java Features in Behaviors

###  1. Introduction

RodDev is a Java framework allowing anyone to create basic robot behaviors.  The framework has been created as part of the student project "Rob".

### 2. Downloading RobDev

To download the latest version of the framework [Click Here](https://github.com/RoboboUPMC2016/RobDev/raw/master/dist/RobDev.jar). 

###  3. Creating a Behavior

Since RobDev is a Java framework, we recommend usage of a IDE as [Eclipse](https://eclipse.org/downloads/) although a simple text editor can be sufficient.
A behavior is actually a basic Java class contained in a single file. This file **must** respect conventions below:
* File name respects the pattern *.java
* The class musts implement interface robdev.Behavior

Basically you can use the template below:

```java
import robdev.*;

public class MyFirstBehavior implements Behavior {
	

	public void run(Actions actions) {
		// define your behavior here
	}

}
```


###  4. Handling Events Using "When" Instruction
###  5. Testing a Behavior
###  6. Using Java Features in Behaviors