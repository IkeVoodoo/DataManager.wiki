Hello! In this page I am going to go over on how to get started with the DataManager library.

## Installation
First things first, make sure you got the latest release, you can get it [here](https://www.github.com/IkeVoodoo/DataManager/releases/latest)

Second, I am assuming you know how to add .jar files to your project, if you do not, is how you can do it:

- [IntelliJ Installation](https://www.jetbrains.com/help/idea/library.html#define-a-project-library)

- Eclipse:
Right click on your project.
Select "Build Path"
Click on "Configure Build Path"
Click on the "Libraries" tab and select "Add External Jars" (If the library is not located in the project) otherwise select "Add Jars"
Navigate to the location of the library.
Click "Apply" then "Ok"

## Basic Usage
Now that you have the library, we are ready to start using it!

I am assuming that you know how to use java and you know how to create packages and classes.

To test out the library, in your main method put this:

```java
Data data = DataManager.loadData("Your_Example_File_Path");
for(DataFragment fragment : data.getFragments()) {
    System.out.println(fragment);
    for(Object obj : fragment.getObjects()) {
        System.out.println(obj);
    }
    System.out.println();
}
```

Now, What does this code do?

Let me explain!

On this line: `Data data = DataManager.loadData("Your_Example_File_Path");` we tell DataManager to load the file we specified to a Data object.
Then, we iterate over the DataFragments of that object.
For each DataFragment, we print its name out.
And then, we iterate over every object in that DataFragment and print its value.

So for example, if in our file we put this:

```
# This is a fragment, don't worry too much about it right now, ill explain this later on.
>FRAG Hello
str: Hello! I am some text :D # A string
int: 45 * 2 # Numbers and mathematical evaluation
bool: true # booleans (true or false)
# Close the fragment
>END
```

It will spit out:

```
Name: Hello
Hello! I am some text :D
90
true
```

To save the DataObject, simply call:

`DataManager.saveData(data, "Path_To_Your_File");`

## Other topics
- [Introduction to DataFragments](https://github.com/IkeVoodoo/DataManager/wiki/DataFragments/)
- [Introduction to DataTypes](https://github.com/IkeVoodoo/DataManager/wiki/Data-Types/)
- [Docs](https://github.com/IkeVoodoo/DataManager/wiki/docs/)