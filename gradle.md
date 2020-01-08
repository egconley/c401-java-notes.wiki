# Do this
1. `gradle init`

2. ... select options, Groovy, JUnit 4

dependencies in Java - there are a bunch of sources, jcenter() has a bunch, so gradle builds jcenter as a repo

gradlew - helps you run tasks

`./gradlew test`, `./gradlew tasks` tells you all the tasks

3. in intelliJ - navigate down to the file structure to the level of build.gradle

# ... rather than clicking start new project.

alt enter will tell you what's wrong in intelliJ

@Test is an annotation that comes with junit.

## ArrayList comes from java.util.ArrayList
ArrayList<Integer> nums = new ArrayList<>();
// add things
nums.add(3);

for (int i=0; nums.size(); i++ {
  System.out.println(nums.get(i)); // instead of nums[i]
}

for (int number : nums) { // works on all iterables
  System.out.println("a value printed with forEach " + number);
}

// Lab 02
Rolling Dice - return array, not array list
When you write you Library, don't use the main method.

// Code Challenge 02

move ArrayReverse.java 



