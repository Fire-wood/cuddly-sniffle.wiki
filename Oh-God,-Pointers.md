For those that recognise pointers, you're probably groaning. If you don't recognise it, well then you've got nothing to worry about.

Pointers are, conceptually, very simple. In practice though, they can become very abstracted and confusing. Let's start with a practical code problem.

-Very big data struct-

This would be cumbersome to repeatedly make a copy of to pass to a function. Since the struct instance already exists somewhere, what if we just told the function where to find the instance? This is where pointers come in. 

A pointer simply stores the location of some data; it's a memory address. Pointers are declared using the * symbol in front of a type. The reason for the type, is that the compiler checks what type of data is at the address stored in the pointer [Verify]. It's gonna complain if the pointer `int* a` isn't pointing to the memory address of an integer.

Okay cool, so we know we can pass the address of the instance, but how do we get its address? At the moment it's just an object.
Now we introduce the `&`, which returns the address (a pointer) of some data.

    int a;
    int* b = &a


Don't do `int *a;`
The compiler treats them the same, but it's better to think of integer pointer as a type `int* a;`