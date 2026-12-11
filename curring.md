# javascript curring 


        function add(a){
            return function add2(b){
                return function add3(c){
                    return a+b+c
                } 
            }
        }
        let r=add(1)(2)(3)
        console.log(r)