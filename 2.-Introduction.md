> Goal: Create a simple FRC robot project with a drivetrain that will drive in **teleop** and **autonomous**

Here is an important reference regarding FRC robots and programming that you should use often: [WPILib Documentation](https://docs.wpilib.org/en/latest/index.html).  Bookmark it on your computer is you haven't.

# Java Classes

A Class is a file of code that represents a real-world concept (Example: Car, bicycle).  Classes have three main sections: Fields, Constructor (special method), and Methods.

Below is an example showing the three sections.

``` Java
public class DrivetrainSubsystem extends SubsystemBase {
  // *** Fields ***
  // (Can also be called variables or attributes)
  // Immediately after the class declaration.

  // Three things are needed to declare fields:  access modifier(s) (private or public), data type and name

  // This is an instance variable (Non-static field)
  private double fieldOne;
  // This is a class variable (Static field). Belongs to the class, not instances of the class.  There is only one value for all instances of the class
  private static double fieldTwo;
  // This is a constant (uses 'final' and 'static' modifier)
  private final static double FIELD_THREE;
  // This is a class field that once an initial value set, the value cannot be changed again. (used 'final' modifier)
  private final Spark leftMotor;

  // Fields are usually private (We will use methods to access field information from another class)


  /** Creates a new DrivetrainSubsystem. */
  public DrivetrainSubsystem() {
    // Constructor method has the same name as the class.
    // Is called once when an instance of an object is declared.

    // Sets field values for each instance. (This can be done when the fields are declared but I perfer doing in the constructor)
    leftMotor = new Spark(0)
  }

  // *** Methods ***
  @Override
  public void periodic() {
    // Special WPILib Method this is called by the robot 
    // program every 20 ms.
  }
  // Three things are needed to declare methods:  access modifier(s) (private or public), data type and name.  
  
  // There are two main types of methods
  public void setVelocity(double optionalParameter) {
    double multiplier; // This is a local variable.
    // Set methods set values
    // Parameters are optional and need: data type and name.
    // Void is used when a method does not return any type.
  }

  public int getVelocity() {
    // Get methods get values for other classes
    return velocity;
  }
  public boolean isActive() {
    return true;
  }
```
# 3rd Party FRC Libraries

3rd Party FRC Libraries are premade classes that are specific to FRC robots.

# Objects

Objects are instances of a class that you create to use the class in code

Create by declaring (naming), instantiating ('new') and initializing

``` Java
leftMotor = new Spark(0);
```

Can have multiple instances of classes (e.g. A family can own three different cars, Drivetrain has 4 TalonFX motor controllers.)

# Naming conventions

Names must be descriptive

## Classes: CamelCase

Let the person reading the code know what type of class: Subsystem, Command, etc.

```Java
DriveSubsystem
TurnToAngleCommand
```

## Attributes/Fields: camelCase

Let the person reading the code know what the field is for: Motor, Gyro, Solenoid, etc.

```Java
rightMainMotor
```

## Methods: camelCase()

Start with 'set', 'get' or 'is'.  Let the person reading the code know what you are setting, getting or checking. 

```Java
setIntakeMotorSpeed()
getIntakeMotorSpeed()
isIntakeMotorAtSpeed()
```

## Variables: camelCase

```Java
currentSpeed //get away from using 'm_Speed' 
```

## Constants: ALL_CAPS

```Java
GEAR_RATIO
```

# VSCode (WPILib Version)

The following is some useful information regarding the WPILib version of VSCode.

## Useful Shortcuts 

- Open / Close Explorer (Ctrl + B)

- Select an open Editor (Ctrl + Tab)

- WPILib Command Palette (Ctrl + Shift + P)

    - Can open RioLog without redeploying by typing 'Rio..'

- Open / Close Terminal (Ctrl + `)

- Build / Deploy code (Shift +F5)

  - Deploy ROMI robot (F5)

- Rename all intances of a word (F2)

## Turn on Auto Save!!!

  - File → Check 'Auto Save'

## Intellisense 
 >TODO Need to add info about

## Commenting code

```Java
// Single line (Ctrl + / to toggle comment on and off)

/** Multi Line 
 * Usually used to document information about methods and classes.
*/

//TODO - Used to comment something that still needs to be updated.
```

## Suggested Extensions

- Bracket Pair Colorizer

- Git History

## Simple debugging

> TODO find a better place for this.

- We currently use 

```Java
System.out.println(value);
```

- Logging and test code needs to be researched by a student so we can start using.

## Source Control (will use Git Desktop) 

>TODO Add info on creating an account and getting access to WarriorBots6421 private repositories.
