# Coding Standards

The majority of the code for this project will be JavaScript. To be able to develop new features more quickly we will impose a standardized formatting system. This will encourage consistency throughout the codebase and allow different members of the team to work on each other’s code more easily.

## Whitespace
To indent new lines, we will use tabs instead of spaces. This applies for if, for, and switch statements. A single tab will be used in a block inside these statements. For example:
```javascript
if (condition) {
	//inside if statement
}
```
**Note:** Code blocks from here on may look a little weird due to just copy/pasting from the design document.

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
