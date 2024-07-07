A HyperTalk/Objective C crossover event.

## Data Types

### Basic Types

`byte -- signed 8 bit integer`

`short -- signed 16 bit integer`

`int -- signed 32 bit integer`

`long -- signed 64 bit integer`

`unsigned byte`

`unsigned short`

`unsigned long`

`unsigned int`

### Arrays

`type<size> <as | -> > variable`

## Basic Actions

### Variable Creation

`type <as | -> > variable`

`unsigned long as my_addr`

### Assignment

`put 10 + 1 into my_variable`
`put 10 + 1 -> my_variable`
`my_variable <- 10 + 1`

## Basic Structure

### Function

    function my_function with int as argument_1, char[50] as argument_2
        some_int as int
        put 55 into some_int
        put 55 -> some_int
        some_int <- argument_1 + argument_2
    end function

    call my_function with argument_1 10, arugment_2 20
    [my_function argument_1 10, argumnet_2 20]

### Class

    class MyClass
        some_int as int
        some_addr as unsigned long
        some_string<50> as char
        
        on constructor 
            37 -> some_int
        end constructor

        function add_to_some_int with int as num_to_add
            put some_int + num_to_add -> some_int
        end function
    end class

    myInstance as MyClass
    
    [myInstance add_to_some_int num_to_add 50]