Typescripts popularity has increased over the last view years. It was mentioned in several talks at my school. Yet, it still is kind of a mystery to me. What is it exactly and why should we use it?

> ‘TypeScript adds additional syntax to JavaScript to support a tighter integration with your editor. Catch errors early in your editor.’ ~ [typescriptlang](https://www.typescriptlang.org/) <br>

Makes sense right? No? Well, it does not say much to me either. ‘Catch errors early’ sound very good though. But how does it do that? Let’s find out!

### What is Typescript?
Typescript is a programming language created by Microsoft. It is an addition to Javascript that adds static typing to the language. <br>
I think we all have been there: you try to run your code and all you get is errors or (even worse) just ‘undefined’. Typescript is able to prevent you from making these kinds of mistakes.
TypeScript has a static type checker. This means it check the kinds of values that are used in the code. Because it can check those values, it can also detect errors before actually running the program. 
In the end Typescript compiles to JavaScript, so the Typescript code can run in any environment that supports Javascript.

### Types
In order to let the type checker find the errors we have to declare types. With those types, we can describe how we plan to use the data. This way Typescript can tell if the program is written correctly before running it.

Here is an example:<br>
<img width="821" alt="obj = ( width 10, height 15 )" src="https://user-images.githubusercontent.com/70577898/174442792-90d98666-4093-425c-bf05-c5a560b15f41.png"><br>
Without Typescript we probably would not see this. There would be an error and after a while of struggling, you would see that is was a stupid typo. How great is it to get that error immediately and, even better, a hint how to fix it?!

Here is another example:
```
function plusSum(a: number, b: number) {
    return a + b;
}

let a = 7; 
let b = “9”;

my_sum(a, b);
```

Typescript sends the error: ``Argument of type 'string' is not assignable to parameter of type 'number’.``
This happens because you said b should be a number with``b:number``, so the type is not correct.

**Types of Type**<br>
There are a lot of types in type script. 
Here a view examples:
- Boolean
- Number
- String
- Any & unknown (type can be anything)
- Void (when no value returned)
- Never (something that should never occur)
- Intersection (has more types in one type -> both are correct)
- Union (Can be different types but can not contain multiple types at once)

### Why use Typescript?
Typescript…
- Is more reliable
- Is easier to refactor
- Avoids silly errors
- Makes you think before you start coding: You have to think what data (and therefore also what types) you are going to use

##
### Sources
- https://www.typescriptlang.org/
- https://serokell.io/blog/why-typescript 
- https://en.wikipedia.org/wiki/TypeScript 
- https://www.w3schools.com/typescript/typescript_intro.php 
- https://www.codemotion.com/magazine/backend-dev/why-you-should-use-typescript-for-your-next-project/#:~:text=TypeScript%20is%20a%20superset%20of,%2C%20and%20object%2Doriented%20programming 