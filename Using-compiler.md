Once you have the executable built, you can use it to compile a basic program.
# Compiling demo program
One thing to keep in mind is that as of now, **you need to run the compiler from the root directory of the project**. This is because of the `./c_files/sleep.c` file that CaffeineC needs access to to build. I am working on somehow integrating it or something, but it's not done yet.
## Writing a simple program
In this demo, we will define two variables, write a function to add them together and return the result, and finally we will print the resulting number.
### Defining variables
The first step will be defining a couple variables. In this case we will define two integers (numbers) to later add together. The syntax for defining a variable is `var <name>:<type> = <default_value>;`
So let's create a new file, we can call it `demo.caffc`, and at the top we will write this:
```
var a:int = 5;
var b:int = 10;
```
This will simply create two new variables: a, and b, and set them to 5 and 10. As of now, there only exist data types for int, float64, string, and duration.
### Defining add function
The next step will be writing our function. 
> [!IMPORTANT]  
> CaffeineC currently requires functions to be defined before they are first called by the program. This is a flaw in the compiler, and it will be fixed soon.

Anyway, we can now use the `func <name>(<args>...): <optional_type> {}` syntax to define a new function.
> [!NOTE]  
> If a return type is not supplied for the function, it will default to `void`
We can simply append the following code to define the add function:
```
func add(x: int, y:int):int {
  return x + y
}
```
This will define a new function called `add` with a return type of `int`, and two `int` arguments called `x`, and `y`.
When called, the function will add `x` and `y` together and return their value.
> [!NOTE]  
> The return statement does not need a semicolon at the end of the statement
### Calling the function and printing the result
This step is pretty easy, and similair to other languages. CaffeineC doesn't use braces for built-in functions. So the `print` function looks similair to the print function in python 2.7

To perform this last step we simply append this line to the end of the file:
```
print add(a, b);
```
This calls the `add` function and supplies the `a` and `b` variables as arguments for the function.
### Full demo program
Here is the full code for this example:
```
var a:int = 5;
var b:int = 10;

func add(x: int, y:int):int {
  return x + y
}

print add(a, b);
```
## Compiling the program
To compile the program, you use the `CaffeineC` (or `CaffeineC.exe` on Windows) binary that you built using `go build ./src`. 

The compiler binary currently has only one subcommand, called `build`. To build the projet we just wrote, we run:
```bash
./CaffeineC build demo.caffc
```
Once the command has completed (should be pretty fast), you will be left with a new binary file named `output` in the directory where you ran the command. When you run this binary, you should get an output similair to this:
```log
> ./output                                                       
15
```
Yay! Your first CaffeineC program.
# Compiler options
The compiler has multiple options that affect it's behaviour. Here is a list with some explanation and examples.
## File output
The `-o` option allows you to specify the file name for the compiled binary. This can even be a file name with a directory, for example `-o build/output` will copy the compile binary to the `build` folder and name the binary `output`.
## No-Clean
This option is very good for debugging. While the compiler is running, it creates a temporary directory, where it places multiple files that are required to compile the program. If the `-nc` option is used, the compiler will not remove the temporary direcotry or it's contents. It is useful if you want to have a look at what is happening.
## Numbers as variables (joke)
This option is only meant as a joke. It allows you to use numbers as names for variables. To use this, simply append `-nv` before the name of the file that is being compiled. This option allows you to write programs like this one:
```
var 1:int = 5;
var 2:int = 10;
var 3:int = 1 + 2;

print 1 + 2 + 3;
```
Which will print `30` in the command line.