# welcome to **lamrop**!

#### this is a repository for my ongoing project [**lamrop**], a programming language originally based in _python_ [moved to _HTML_ for website editor] with six basic functions with some added ones later on. this was loosely inspired by many other programming languages out there, and i combined my ideas to create lamrop.
----
## what does lamrop stand for?

#### lamrop stands for the six different things i first added into the programming language: **`l`eft, `a`dd, `m`inus, `r`ight, `o`utput and `p`lus-element.**
----
## how lamrop works

#### lamrop has a preset _array_ and _array pointer int_, a _stored variable_, and an _output string_. these four variables are manipulated by the operators.
#### all operators have a single character tied to them, with some requiring additional characters to modify the code processed.
----
## operators

- `p` adds a new element to the array [preset to 0].
- `l` and `r` decrement or increment the array pointer int by 1 [move the array pointer right or left along the array].
- `a` and `m` decrement or increment the element that the array int points to by the stored variable's amount [preset at 1].
- `o` outputs the output string.
- `s` changes the stored variable's value to the value the array int is pointing to.
- `+` adds the int value of the element the array int points to on the right side of the output string. it adds the ASCII character equivalent of the int if immediately followed by 'c'.
- `i` outputs the output string and the stored variable assigns itself the user input depending on what immediately follows it:
    ```
    if followed by 'f', the stored variables takes in a float input.
    if followed by 'i', it takes in integer input.
    if followed by 'c', the array pointer int transfers its value to the input string for a moment. if the int fits, it will get the nth (where n is the array pointer int value, and note n can be 0) character in the string and assign it to s.
    ```
- `n` compares the number pointed to in the array with the stored variable.
    ```
    comparisons:
        nl - greater than or equal to
        ng - less than or equal to
        ne - not equal to
        ee - equal to
        ll - less than
        gg - greater than
    if these comparisons turn out to be true it will process the code inside the 'n' and ':'. if false it will skip the code.
    example code: ppiiaiiraslnllr+ol:nggs+o: [input two numbers and it will output the one with larger value.]
    ```
- `x` multiplies s to the number pointed to in the array.
- `d` divides the number pointed to by s, except if followed by 'd' which it will instead get the modulus (mod), then assign the result to the number pointed to.
----
current lamrop version: 1.0.15
----
[click me to go to the lamrop editor website.](https://chippendemi.github.io/lamrop/)