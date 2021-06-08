## What is TypeScript?

TypeScript provides static typing, classes and interfaces. It has to be compiled via a TypeScript compiler or babel to normal JavaScript. You can still make use of JavaScript's dynamic typing system, but are not bound to it anymore.

It is mostly used for very complex applications that uses a lot of functions and data.

TypeScript is actually just a superset of JavaScript. With TypeScript you can easily bind data to each other. There is an ecosystem of various types that can be used that aren't known in JavaScript.

It's also supposed to be easier to debug. They have implemented a compile-time error feature that can check for errors while compiling the application. Because of this you might save a lot of time searching for a bug, since you don't have to wait all the way.

When you have a big project, dynamic typing can be tricky, and cause a lot of unknown errors. TypeScript wants you to set a type for each variable, so it knows immediately when to throw an error if it received the wrong type.

Javascript doesn't care what type it is, TypeScript cares very much.

## Examples

For instance lets create a type.

```jsx
interface Fruit {
	name: string,
	age: number
	color?: string  // By adding ? we can tell TypeScript that this property is optional
}
```

We can now create an item with the type we have just made

```jsx
const banana: Fruit = {
	name: "Banana",
	age: 2,
	color: "Yellow"
}
```

If you were to call banana.weight TypeScript will give you a detailed error like so

```jsx
// throw an error: Property 'weight' does not exist on type '{ name: string; age: number }'.
```

Would you do the same in JavaScript you'd get 

```jsx
// undefined
```

You can use every interface as a type. Even within functions you can type the arguments.

```jsx
function eatFruit(fruit: Fruit, eat: Function) {
	return eat(fruit)
}
```

## Conclusion

TypeScript can be very useful for big and complex projects. When there is a lot of data you want to make sure each variable is typed so you can find bugs straight away.

The size of TypeScript also increases the project size, therefore it is not advised to use TypeScript in smaller projects, as it can impact the loading speed of the website.

In the end, it's always situational whether to use a framework or not. Just like React, Vue and Angular, TypeScript has it's own use case.

Nevertheless it's definitely important to keep an eye on TypeScript.