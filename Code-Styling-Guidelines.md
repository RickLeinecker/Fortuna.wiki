The majority of the code for this project will be JavaScript. To be able to develop new features more quickly we will impose a standardized formatting system. This will encourage consistency throughout the code base and allow different members of the team to work on each other’s code more easily.

**Note: Code blocks may look a little weird due to just copy/pasting from the design document.**

**_As a friendly reminder: These are guidelines. Their purpose is for consistency and work optimization purposes._**

## Whitespace
To indent new lines, we will use tabs instead of spaces. This applies for if, for, and switch statements. A single tab will be used in a block inside these statements. For example:
```javascript
if (condition) {
	//inside if statement
}
```
The opening and closing brackets of if, else, for, while, and switch statements will be on the same line as the closing parenthesis, separated from the conditional closing parenthesis by a single space (or separated from the ‘else’ keyword in the case of else statements). If-else statements will be formatted like the following:
```javascript
if (condition) {
	//if block
}
else {
	//else block
}
```
The same formatting should be used for class declarations, hard-coded object/style definitions, and function declarations.

In general, complex math expressions should be a fairly rare occurrence in well-written code for this project; most of this system is designing how the user-interface should work, not calculating complex solutions math problems. Because of this, we leave the specification for spaces around operators in complicated expressions up to the discretion of the person writing the code to do whatever he feels is most readable. As a high-level suggestion, it is usually helpful to use a single space on both sides of an arithmetic operator like the following:
```javascript
const newWidth = RAMP_WIDTH + this.lChild.boundingBox.w + CENTER_WIDTH + this.rChild.boundingBox.w + RAMP_WIDTH;
```
A single space will never be used as the first character after an open parenthesis in a function call or declaration, or after an open bracket in an array access. Multiple parameters will be separated by a comma and a single space. This can be seen in this example:
```javascript
function someFunction(x: number, y: number): number {
	return x + y;
}
myArray[0] = someFunction(myArray[2], 27);
```
In type declarations (discussed below), the return type will be specified with a colon followed by a single space, as can be seen above.

A space will not be used between variable names and the increment or decrement operator. A space will be used on either side of the assignment operator.

Within a class or file, two methods will be separated by an empty blank line. Blank lines can be used within a method at the discretion of the person writing the code to make things look cleaner, or to separate related code within a method.

As a general rule of thumb, if statements and loops should always have curly braces, even when not necessary.

## Flow Typing

Despite being a really neat programming language, JavaScript can be annoying to develop large amounts of code in when it isn’t typed. We will handle this by using Flow as a static type-checker to protect us from accidently shooting ourselves in the foot, as well as to make the expectations of what we intend our code to return very clear for future use.

All functions except for a constructor should define their return types with flow, including private functions and exported public functions. This makes it easy to see what type of data gets returned from calling a method. Method return types will be listed after the header of the method followed by a colon, a space, and the return type, before the opening curly brace. In addition, all parameters for every method will have their types defined. For example:
```javascript
function add(x: number, y: number): string {
	//logic
	//return some string
}
```
All member variables in a class should also have their types directly specified. This makes it clear what these variables are intended to be in the event someone else needs to read and understand the code later. It also makes it more difficult for you to shoot yourself in the foot by writing terrible code that has some variable that can be one of several different types forcing you to tip-toe around whenever you look at the variable.

State and Prop types should be declared above the class for each React Component for which they are non-empty. If necessary, the props type can be exported so that whatever parent class is passing in the props can label the types of their variables. As an example, see below:
```javascript
type Props = {|
	foo: number,
	bar: string
|}

type State = {||}

class SomeComponent extends React.Component<Props, State> {
	//class definition
}

export default SomeComponent;
```
All flow object types should be ‘exact’ as defined by the flow documentation. In practice, this means that the type definition should be surrounded by the vertical bars when defined. This means that no extra fields are allowed; the fields listed are promised to be provided, and no fields that aren’t listed will ever be provided. 

_Const_ variables created within the logic of an object do not need to be typed if it is clear what they are. If it is not intuitive what it is, it should be specified.

## Class Definitions

Classes will have their parts defined in the following order which is well-defined:
* Local Variables
* Constructors
* Methods

See the following class definition as an example:
```javascript
class MyClass {
	localVar1: number;
	localVar2: number;

	constructor(x: number) {
		//super(); if necessary
		
		this.localVar1 = x;
		this.localVar2 = 0;
        }

        function add(i: number): void {
	        this.localVar1 += i;
	        this.localVar2++;
        }

}
```
Final constants that are used throughout a class should be defined outside of the class, so that they do not need to be exported by this class and imported by other classes that don’t need them.

Constructors will never return a pre-defined object; in the real world this is almost never used and equivalently almost never needed when it is used.

## Complex and Multi-Line Statements

All lines should fit within the typical 80-character width. Lines that don’t fit within this width should be separated onto multiple lines. Constructing a complex object or calling a function with multiple arguments should be formatted so that each key: value pair is on its own line, and each argument is on its own line respectively. For example this is a clean way of declaring a style that is long enough that it can’t be inlined:
```javascript
const style = {
	backgroundColor: ‘#ffffaa’,
	height: ‘500px’,
	justifyContent: ‘center’,
	width: ‘100%’
}
```
Similarly, complex export statements (usually for exporting many constants) should contain the leading curly brace on the same line as the export statement, and then each value being exported on its own line. For example:
```javascript
export {
	CENTER_WIDTH, 
	RAMP_WIDTH, 
	VPADDING, 
	EMPTY_STATEMENT_HEIGHT, 
	SET_VARIABLE_SET_WIDTH, 
	SET_VARIABLE_TO_WIDTH,
	FOR_BLOCK_FOR_WIDTH,
	FOR_BLOCK_SEMICOLON_WIDTH
};
```

## Imports and Exports

To avoid a massive amount of JavaScript being in the same file, classes should be refactored into their own file when reasonably possible. This especially includes react components, which should be in their own file in all cases.

In a file containing a single class, export the class as the default class. As an example:
```javascript
class MyComponent {
	//class definition
}

export default MyClass;
```
In the vast majority of cases, this is all that needs to be exported. The second most common use of exporting is when exporting a helper function (the advantages of which are described below). In this case, simply export the function instead of the class. Finally, certain classes might need to export several constants, in which case they can simply be exported with the export keyword. export and export default should be used in favor of module.exports = .

To import, use the import keyword and specify the path to the file you wish to import. For example:
```javascript
import Vec from './Vec.js';
```
_import_ should be used in favor of require(). The name of the class or helper method imported should match the name of the file. A class in Vec.js should be imported as Vec. A helper function exported as default in myHelperFunction should be imported as myHelperFunction.

## Naming Conventions

We will follow the following commonly accepted naming conventions:
* Variables and functions should have names assigned in lowerCamelCase. 
* Classes should have names assigned in UpperCamelCase.
* The name of a file should match the name of its default export. 
    * The implication of this is that the name of the default export should be specific enough that it isn’t going to result in name collisions in the project. 
* Global constants should be in UPPER_UNDERSCORE_CASE. These are only  for constants for which the value is known before runtime, not for anything declared as a const in a method (which could have different values if this method were run at different times), for example.

By using the same name for a class being exported, the name of the file, and what that class is imported as somewhere else, it is very easy to find all usages of some method or class.

Enum values should be in UPPER_UNDERSCORE_CASE as they are pretty much constants that are known before runtime.

## Using React Features

The most common React methods that will be needed, listed roughly in order of their usefulness are:
* render()
* componentDidMount()
* componentDidUpdate()
* setState()

Information on these lifecycle methods is available in the [React Documentation](https://reactjs.org/docs/react-component.html#the-component-lifecycle).

In addition, the state and prop types of every react component will be specified after the extends statement. React components with no state or props should be declared as follows:
```javascript
class BasicComponent extends React.Component<{||}> {
	//class definition
}
```
This specifies that the component will have a strictly-empty set of props, and no state.

## For Each Loops

In JavaScript, it can be dangerous to iterate over all the properties of an object. Because of this, for each loops should only be used to iterate over objects such as arrays, or strings. Specifically, the following is bad practice:
```javascript
const myObject = getObject();

for (key in myObject) {
	//do something with key
}
```
Whereas iterating over an array with a for… of loop is okay:
```javascript
const myArray: Array<string> = [‘A’, ‘BCD’, ‘EFG’];

for (myString: string of myArray) {
	//do something with myString
}
```
![vulnforinloop](https://user-images.githubusercontent.com/24559442/70787578-fd2cf480-1d5c-11ea-904a-9e7e3eb1b549.png)

Why is this the case? For-in loops will iterate over every property in the object, but also in the object’s prototype. There is nothing stopping someone from unintentionally (or perhaps intentionally in a misguided way) modifying the prototype Object. This could result in all your for-in loops having values you don’t expect because some unrelated code somewhere ran that modified Object. The picture above is a demo showcasing how problematic this could be. In addition, note that for-of loops are still safe to use because they do not have this vulnerability.

## Helper Methods vs. Utility Classes

Many times there will be some design logic that needs to be used by multiple classes across different files. Of course, repeated code that does the same thing should be avoided whenever possible. There are a few ways of handling this:
* The first place this is needed extracts the logic into its own function. This function can be exported as from the original class.
    * This approach has several obvious flaws, the most striking of which is that the function that is being exported usually has very little to do with the class that is exporting it, so it doesn’t make sense as a good place to put that code.
* The shared logic is extracted into a Utility Class that has functions for getting certain data or performing certain actions. This utility class holds many of the related functions
    * This does a much nicer job of compartmentalizing the shared code, but has the disadvantage that this utility class winds up being a massive dependency in practice. Each of these (often unrelated methods) have their own dependencies. When one component needs a single one of the utility methods, it has no choice but to include the entire file. This includes a bunch of code that shouldn’t be required by it, and also all of the code that code depends on, et cetera.
* The shared logic is put into its own helper function which is exported from its own file.
    * This is the approach we will be using, since it handles the flaws of both other approaches very well. The only potential downside of this approach is that you wind up with a lot of different files that you have to shuffle through if you have really complicated logic.

Helper methods should be in a single file of their own and exported as the default export for that file.

## Var vs. Let vs. Const

The **_var_** keyword should never be used for anything; it is unintuitive for variables to be block-scoped and weird things happen when variables are hoisted to the top of a function. If a variable really needs to be chanced, it can be block-scoped with **_let_**. If the variable is a temporary placeholder for some value, it should be stored in a **_const_** variable, so that the author can be confident that it won’t get changed by accident somewhere, making code much easier to debug.