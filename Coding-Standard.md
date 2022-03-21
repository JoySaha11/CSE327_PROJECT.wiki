#  Coding standards: (PHP)

## Introduction
Coding standards are a set of instructions for a specific programming language that define the style and procedures that should be followed when writing code. The code I write must be understandable to our teammates. A coding standard is a set of rules that everyone on the team must follow in order to understand the code.

###  Naming Conventions:
### Variable Name:
The name of the variable should be written in lower case. The names of all variables in the current scope should be completely unique. Variable names should include entire words or intelligible abbreviations to convey the content they will contain. For multiple word variable the should in “lower_case_with_underscores”.

**Example:**

      $first_name
      $last_name
      $number_of_months
      $name_of_house
      for Boolean type variable is_male = True



### Constants Name:
 All constants should be written in capital letters, with underscores separating words.
 **Example:** 
        define( 'DOING_PHP', true );

### Class Name:

Capitalized words separated by underscores should be used in class names. Any acronyms should be written in all capital letters.

**Example:**

     class Product_Category{ }
     Class Pro_Cat{}

### Method Name:

Any amount of letters, numerals, or underscores can follow a letter or underscore in a valid method name. 

   **Examples:**

          function foo($arg_1, $arg_2, /* ..., */ $arg_n)
          {
          echo "Example function.\n";
           return $retval; }

### Class Name: 

Any number of letters, digits, or underscores can follow a letter or underscore in a valid class name. 

**Example:**

      class SimpleClass
      {
       public $var = 'a default value'; }

### Indentation and spacing:

Indentation and spacing should be constant throughout the code. Many programmers prefer a 4-space or 2-space indentation. Each layered statement in PHP is called a nested statement. 

**Example:**

     function foo() {
     $x = 2; print($x);
     }
     function bar() {
     print(1);
     }









