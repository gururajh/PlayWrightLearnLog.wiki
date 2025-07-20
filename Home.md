Welcome to the PlayWrightLearnLog wiki!


## Playwright notes

> - why playwright - why not other tools
> - why is it gaining traction

## Reason

> - Open Source Tool - Microsoft - Web Browser Automation
> - Framework for automating web browsers - E2E Tests, Web Apps, Mobile Web Apps, API
> - Dedicated API for Testing and interacting with web API's
> - Open Source Node.js library.
> - 

## Salient Features
> - Works in multiple browsers - Chromium ( chrome, edge), Firefox, Webkit(Safari)
> - Multi Language - JS, TS , Java, Python,.Net
> - Easy setup and configuration
> - Functional, API , Accessibility
> - Built Reporters , Custom Reports
> - CI-CD, Docker
> - Parallel Testing
> - Auto Wait
> - Built in Assertions
> - Frames, shadow DOM

## TypeScript
> - its a branch of Java Script - It adds extra features to java script
> - save the file in .ts extension
> - The compiler converts it into Java Script.
> - Type Script is Type Safety - Java Script isn't.
> - Errors can be identified at the time of compilation/ while writing the code - while in js - it can be done at the run time
> - Java script runs in browser, node.js or any js environment.


## Pre - Requirements for installation / setup.

> - Node.js (npm-node package manager)
> - Type Script compiler.
> - VSCode Editor

## Variable

> - Container which can hold / store some data.
> - var  , let , const - we can create variables using this 3 syntax.

### Variable name declaration
```var age:number=30```
```var age=30```


``let x = 10;``
``let studentName = "John";``


### var vs let vs const

> - Scope of variable
> - Declaration of the variable ( value assignment)
> - Re declaration
> - Re initialization / Re-Assignment.
> - Hosting.

> - Var -  we do not use this in modern JS/TS. avoid it because it has function scope and can lead to unexpected behaviour.
> - let - use let when you need a variable that can change.
> - use const - when the variable value should not change.


### - Scope - Accessible area - ( Functional scope and Block scope)

> - var-(functional scope)
> - let , const ( Block scope)
> - Example 1
`var(Functional`
'function varScope()
`{ `
  `if(true)`
`{`
  `var msg="Hello world";`
  `console.log(msg);`
`}`

`}`

varScope();







