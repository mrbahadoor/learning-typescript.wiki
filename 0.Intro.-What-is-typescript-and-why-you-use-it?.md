**Typescript** is a superset (builds on) of JavaScript. Typescript needs to be compiled into vanilla JS before it can be read by a browser.

Reasons:
* Less error-prone
* Nicer syntax

Features:
* Applies JS workaround when code is compiled
* Add types
* Extra error checking on compilation which can be prevented at runtime

Example of vanilla JavaScript limitation without conditions and typecasting:

```
function add(num1, num2) {
  return num1 + num2;
}
console.log(add('2','3')); \\returns 23 since there are no typecasting
```
