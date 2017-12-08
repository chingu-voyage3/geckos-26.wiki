## CODING STANDARDS
### Casing
As typical with most Javascript applications, we use camel case - first letter of first word is lowercase, and the first letter of every word thereafter is uppercase.  
> e.g. `example`, or `thisIsMyVariableName`.

### Typing & Constants
Give your variables a type where possible & predictable, and use the `let` keyword for variables who we know will change and `const` for variables we know will not.
> e.g. `const one: number = 1`, or `let result: number = someNumber * someOtherNumber`

### Indentation & spacing
Configure your VSCode editor to indent with tabs, and set the size to 4 spaces.  You can do this by clicking the menu on the bottom right hand side of the window, and selecting `Indent using tabs` and then `4` as you go through the menus.

When writing a block of code, i.e. a method or class definition, put the opening curly brace on the same line as the name and give one line of padding
```javascript
export class myImportantClass {

    private const someVariable: string = 'foo bar';	

    public getVar: string = () => {

        return this.someVariable;

    }

}
```

When passing parameters into methods, or logging something to the console, pad the brackets with one space either side, and leave a space after each parameter
e.g. 
```javascript
console.log( 'example' );

public addAAndB = ( a: number, b: number ) => {
         
    return a + b;      

};

addAAndB( 1, 2 ); // -> 3
```

### Commenting
Methods should be commented with a brief description using the JSDoc style comments
```javascript
/**
 * Return the sum of a & b
 * @param a - some number value
 * @param b - some number value
 */
public addAAndB = ( a: number, b: number ) => {

    return a + b;

}
```

Complex/ambiguous code should either be rethought and refactored to be simplified and self-explanatory, or should be preceded by an standard Javascript style comment to explain it.  Comments should be preceded by one space after the slashes and should be at the same indentation level as the code it is explaining.
```javascript
/**
 * Return the sum of a & b
 * @param a - some number value
 * @param b - some number value
 */
public addAAndB = ( a: number, b: number ) => {
   
    // return the sum of a & b
    return a + b;

}
```

### Unit Testing
Unit testing helps to ensure that the code we write does what we expect it to do, and as such it's very important to make sure your tests are written to cover at least the [happy path](https://en.wikipedia.org/wiki/Happy_path) of your code (e.g. valid inputs, expected output, etc. etc.).

The tests are written using the Jasmine and Karma libraries, with Protractor to handle any interaction with the browser (fetching the URL and such like), and you should have **at least** one test written for each method.

Tests take the below form, and should be written following the code standards listed above.

```javascript
describe( 'Component name', () => {
    /**
     * Test the addAAndB method from the above examples returns the correct answer
     */
    it( 'Should return the sum of two numbers', () => {
        // expect the result of 1 + 2 to be 3
        expect( component.addAAndB( 1, 2 ) ).toEqual( 3 );
    } );
} );
```

Testing can be a little tricky sometimes, so if you need help getting started or ideas on what to test, please give me (X140hu4) a shout.
Taken from [Olly](https://github.com/ollyjohn/turtles-nineteen/wiki/Code-standards)