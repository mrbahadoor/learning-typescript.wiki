**Type assignment** is when you explicitly declare the type of a variable, function parameter, return value, etc.
```
let age: number = 30;
let name: string = "Alice";

function add(a: number, b: number): number {
    return a + b;
}
```

***

**Type inference** is when TypeScript automatically determines the type of a variable based on the value assigned to it or the context in which it is used.
```
let age = 30; // Inferred as number
let name = "Alice"; // Inferred as string

function add(a: number, b: number) {
    return a + b; // Inferred return type as number
}
```