## Advanced SublimeKSP Features
* Functions can be overridden by using the `override` keyword. If you have two or more functions with the same name, the function with the override keyword will take priority. This keyword goes at the end of the function declaration line. 
* The `import` keyword can be used anywhere in your program, even in callbacks or macros. All of the imported file is inlined at the spot where it is called. For example, you could have a text file of strings on new lines, then import the file inside a list block.
