# Arguments:

function add(a, b){
    let c = a+b
    console.lgo(c)
}

let x=10
let y=20
add(x,y)


# Return statement

fuction add( x,y){
    return x+y
}

let a =10
let b= 20
let r = add(a,b)
console.log(r)



# JavaScript – Types of Functions

## 1. Named Function
A function that has a specific name and is called using that name.

```javascript
function greet() {
    console.log("Hello");
}

greet();
```

>Output: Hello

## 2. Parameterized Function
A function that accepts parameters to perform operations using the given values.

```javascript
function add(a, b) {
    console.log(a + b);
}

add(10, 20);
```
> Output: 30

## 3. Anonymous Function
A function without a name, usually stored in a variable.

```javascript
let greet = function() {
    console.log("Hello");
};

greet();
```
> Output: Hello


## 4. Callback Function
A function passed as an argument to another function and executed inside that function.

```javascript
function greet(callback) {
    console.log("Hello");
    callback();
}

function welcome() {
    console.log("Welcome");
}
greet(welcome);
```
> Output: Hello
Welcome


