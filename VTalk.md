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

`type[size] <as | -> > variable`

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

    function my_function with int argument_1, char[50] argument_2
        some_int as int
        put 55 into some_int
        put 55 -> some_int
        some_int <- argument_1 + argument_2
    end function

### Class

    class MyClass
        some_int as int
        some_addr as unsigned long
        some_string[50] as char

        function add_to_int 
    end class



