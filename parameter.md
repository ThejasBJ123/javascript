# Parameter
systax:
function greet(name){
    console.lgo(name)
}
greet("Hello")  --> Hello

# 1. default paratemeter 
 A default parameter in JavaScript is a value assigned to a function parameter that is automatically used when the function is called without providing an argument or when the argument is undefined.
    <script>
        function greet(name){
            console.log(name)
        }
        greet("Full stack")
    </script>
    
    <script>
        function greet(name= "hello"){
            console.log(name)
        }
        greet()
    </script> 

# 2. optional paratmeter 
An optional parameter in JavaScript is a parameter that does not need to be passed when calling a function. The function can work even if the argument is not provided.
    <script>
        function greet(name, age){
            console.log(name,age)
        }
        greet("rama")
    </script>

# 3. Rest Parameter
A rest parameter in JavaScript allows a function to accept multiple arguments and collect them into a single array using three dots (...).

    <script>    
    function number(...n){
        console.log(n)
    }
    number(1,2,3,4,5,6,7,8)
    </script>

# 4. Destructed Parameter:
Destructured parameters allow us to extract values directly from an object or array and use them as function parameters.

    <script>
    function demo1({name,age}){
        console.log(name,age)
    }
    demo1({name:"rama", age:22})


    