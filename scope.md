var, let, const 
-----------
    |
  keywords

var a = 10
console.log(a)

var a = 20  --> redeclartion
console.log(a)

var a=30  -->
console.log(a)


# Functions block -->  we can redeclare  &  re-inization a variable and their value 



function demo(){
    var a =10
console.log(a)
var a =20
console.log(a)
var b=100
{
    a =30
    console.log(a)
    console.log(b)
}
console.log(b)
}
demo() 


## let --> Block scope -- we can redeclare a let but we can reinitialize

let a=10
console.log(a) --> 10

let a =20 //redeclare
console.log(a)  --> error 

a =30 //reinitialize 
console.log(a) --> 30

# const --> its a block scope we can't able to redeclare and reinitialization / upadation

const a="KGS"
console.log(a) --> KGS

const a="kaizen"
console.log(a) --> error
 
a="kaizen"
console.log(a) --> error 



# scopes in the javascript
---------------------------

1. global scope
2. Local Scope
3. Block Scope / Functional scope
4. lexical scope


# 1. global scope

let city= "Bengaluru"
function demo(){
  console.log(city)
}
console.log(city)
demo()
console.log(city)


function demo(){
    let city= "Bengaluru"
    console.log(city)
}
// console.log(city)
demo()
// console.log(city)



# 2. Local Scope  & 3. Block Scope


function demo(){
  var a = 10 --> local scope
  console.log(a)
  {
    var b = 20
    console.log(b) --> block scope
    console.log(a) -->10
  }
}

# 4. Lexical scope 

which is a nested funciton in JS we can access the outer function variable  inside a inner fucntions but we can't access the inner function variable inside a outer functions This is called as lexical scope.

function outer (){
var a =10
console.log(a)  
return function inner(){
    var b= 20
    console.log(a)
    console.log(b)
}
console.log(a)
console.log(b) 
}
let r =outer()
r()


