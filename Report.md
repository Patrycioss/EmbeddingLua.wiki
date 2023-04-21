# Speed of Lua embedded in C++

## Introduction
When you want users to make additional content for your software like HUD improvements in your MMORPG or functionality in your sandbox game you don’t want them to feel overwhelmed doing it. To prevent this you would make an API that the user can interact with instead of the pure underlying code.
 
Maybe you would even go as far as making it possible for the user to work in a wholly different (usually interpreted) programming language than the original software was made in. You could do this because the other language is easier for novice programmers to understand or because it makes quick scripting easier because the user doesn’t have to think about the things that would come into play with a compiled language. This is called language embedding.

Tooling like this is often used in big title games like World of Warcraft for addons and in Roblox for game functionality. In both these cases the scripting language Lua is used, Lua is interpreted, dynamically typed, and has automatic memory management. 

Embedded languages can also be used during game development to make it easier for designers to implement functionality so programmers can focus on other tasks. In this paper I explore how the scripting language Lua compares in speed to native C++ code and whether the speed difference is significant enough to not use it in game development. 

## References
___Programming in Lua (first edition). (n.d.). https://www.lua.org/pil/contents.html___

___javidx9. (2019, March 24). Embedding Lua in C++ #1 [Video]. YouTube. https://www.youtube.com/watch?v=4l5HdmPoynw___

___Standard library header (C++11) - cppreference.com. (n.d.). https://en.cppreference.com/w/cpp/header/chrono___

___Iterate through Lua Table. (n.d.). Stack Overflow. https://stackoverflow.com/questions/6137684/iterate-through-lua-table___

___Calling C++ Functions from Lua. (n.d.). http://gamedevgeek.com/tutorials/calling-c-functions-from-lua/___

## Method
For my testing I used the chrono time library from the C++ standard template library to make a simple timer to record the time my tests took to complete. I opted to record the time in nanoseconds as many C++ tests returned a duration of 0 because it took too little time. 

![NanoTimer](https://user-images.githubusercontent.com/72610925/233745747-c7d0233c-3f9d-4faa-b5f3-65ea4f7cd597.png)

I do the same test multiple times to get an average duration, sometimes however the first and last result can skew the results a lot, so I left them out of the equation.

![Test](https://user-images.githubusercontent.com/72610925/233745794-a7c57725-322e-442b-8c06-df2ae651da0f.png)


