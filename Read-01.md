# Java Basics [link](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/index.html)

> Software objects are conceptually similar to real-world objects: they too consist of state and related behavior. An object stores its state in **fields** (variables in some programming languages) and exposes its behavior through **methods** (functions in some programming languages). Methods operate on an object's internal state and serve as the primary mechanism for object-to-object communication. Hiding internal state and requiring all interaction to be performed through an object's methods is known as data **encapsulation** — a fundamental principle of object-oriented programming.

> A **class** is the blueprint from which individual objects are created.

> Object-oriented programming allows classes to **inherit** commonly used state and behavior from other classes. In this example, Bicycle now becomes the superclass of MountainBike, RoadBike, and TandemBike. In the Java programming language, **each class is allowed to have one direct superclass, and each superclass has the potential for an unlimited number of subclasses**

> As you've already learned, **objects define their interaction with the outside world through the methods that they expose.** Methods form the object's **interface** with the outside world; the buttons on the front of your television set, for example, are the interface between you and the electrical wiring on the other side of its plastic casing.

> In its most common form, an interface is a group of related methods with empty bodies. A bicycle's behavior, if specified as an interface, might appear as follows:

    interface Bicycle {

        //  wheel revolutions per minute
        void changeCadence(int newValue);

        void changeGear(int newValue);

        void speedUp(int increment);

        void applyBrakes(int decrement);
    }

> To implement this interface, the name of your class would change (to a particular brand of bicycle, for example, such as ACMEBicycle), and you'd use the implements keyword in the class declaration:

    class ACMEBicycle implements Bicycle {

        int cadence = 0;
        int speed = 0;
        int gear = 1;

       // The compiler will now require that methods
       // changeCadence, changeGear, speedUp, and applyBrakes
       // all be implemented. Compilation will fail if those
       // methods are missing from this class.

        void changeCadence(int newValue) {
             cadence = newValue;
        }

        void changeGear(int newValue) {
             gear = newValue;
        }
    
        void speedUp(int increment) {
             speed = speed + increment;   
        }

        void applyBrakes(int decrement) {
             speed = speed - decrement;
        }

        void printStates() {
             System.out.println("cadence:" +
                 cadence + " speed:" + 
                 speed + " gear:" + gear);
        }

> A **package** is a namespace that organizes a set of related classes and interfaces.

How about this?  [link to source](https://introcs.cs.princeton.edu/java/42sort/Counter.java.html)   
 
    public class Counter implements Comparable<Counter> {

        private final String name;     // counter name
        private final int maxCount;    // maximum value
        private int count;             // current value

        // create a new counter with the given parameters
        public Counter(String id, int max) {
            name = id;
            maxCount = max;
            count = 0;
        } 

        // increment the counter by 1
        public void increment() {
            if (count < maxCount) count++;
        } 

        // return the current count
        public int value() {
            return count;
        } 

        // return a string representation of this counter
        public String toString() {
            return name + ": " + count;
        } 

    } 