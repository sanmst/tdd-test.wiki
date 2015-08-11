The project is tagged in Github with following set of requirements covered in each tag:

[1.0](https://github.com/sanmst/tdd-test/tree/1.0_(Requirement_1))

Requirement 1:
 * Create a simple String calculator with a method int Add(string numbers)
 * The method can take 0, 1 or 2 numbers, and will return their sum (for an empty string it will return 0) for example “” or “1” or “1,2”
 * Start with the simplest test case of an empty string and move to 1 and two numbers


***

[1.1](https://github.com/sanmst/tdd-test/tree/1.1_Refactoring_and_Newline_Delimiter)

Requirement 2:
 * Allow the Add method to handle an unknown amount of numbers
 * Allow the Add method to handle new lines between numbers (instead of commas).
 * the following input is ok:  “1\n2,3”  (will equal 6)
 * the following input is NOT ok:  “1,\n” (not need to prove it - just clarifying)

***

[1.2](https://github.com/sanmst/tdd-test/tree/1.2_Refactoring_and_Allowing_the_input_Strings_to_contain_delimiter)

Requirement 3:
 * Support different delimiters
 * to change a delimiter, the beginning of the string will contain a separate line that looks like this:   “//[delimiter]\n[numbers…]” for example “//;\n1;2” should return three where the default delimiter is ‘;’ .
 * the first line is optional. all existing scenarios should still be supported
 * Calling Add with a negative number will throw an exception “negatives not allowed” - and the negative that was passed.if there are multiple negatives, show all of them in the exception message
 * Numbers bigger than 1000 should be ignored, so adding 2 + 1001  = 2
 * Delimiters can be of any length with the following format:  “//[delimiter]\n” for example: “//[***]\n1***2***3” should return 6


***

[1.3] (https://github.com/sanmst/tdd-test/tree/1.3_Complete_Requirements_Coverage)

Requirement 4:
 * Calling Add with a negative number will throw an exception “negatives not allowed” - and the negative that was passed.if there are multiple negatives, show all of them in the exception message
 * Numbers bigger than 1000 should be ignored, so adding 2 + 1001  = 2
 * Delimiters can be of any length with the following format:  “//[delimiter]\n” for example: “//[***]\n1***2***3” should return 6
 * Allow multiple delimiters like this:  “//[delim1][delim2]\n” for example “//[*][%]\n1*2%3” should return 6.
 * make sure you can also handle multiple delimiters with length longer than one char