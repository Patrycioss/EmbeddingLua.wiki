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

```cpp
class NanoTimer
{
private:
  std::chrono::time_point<std::chrono::high_resolution_clock> start;

public:
  void Start()
  {
     start = std::chrono::high_resolution_clock::now();
  }

  [[nodiscard]] std::chrono::nanoseconds Stop() const
  {
     return std::chrono::duration_cast<std::chrono::nanoseconds>(std::chrono::high_resolution_clock::now() - start);
  }
};
```
I do the same test multiple times to get an average duration, sometimes however the first and last result can skew the results a lot, so I left them out of the equation.

```cpp
ObjectTest test(lua);
int max = (100);

std::chrono::nanoseconds lua_total{};
std::chrono::nanoseconds cpp_total{};

for (int i = 0; i < count; i++)
{
  std::chrono::nanoseconds cpp_time = test.cpp_test(max);
  std::chrono::nanoseconds lua_time = test.lua_test(max);
  
  //Ignore first and last result
  if (i != 0 && i != count-1)
  {
     cpp_total += cpp_time;
     lua_total += lua_time;
  }	  
  else std::cout << "!!IGNORED!! ";
  
  std::cout<<"CPP: " << cpp_time.count() << " ns , LUA: " << lua_time.count() << " ns" << std::endl;
}
auto cpp_average = cpp_total/(count-2);
auto lua_average = lua_total/(count-2);
printf("\n \n");
std::cout << "CPP average: " << cpp_average.count() << " ns --- LUA average: " << lua_average.count() << " ns" << std::endl;
std::cout << "CPP total: " << cpp_total.count() << " ns --- LUA total: " << lua_total.count() << " ns" << std::endl;
```

## Palindromes

For my first test I wanted to test the speed of finding all the palindromes up until a million. Even though finding palindromes isn’t very useful for game development it does help with show how fast Lua is at string manipulation, looping and table manipulation.

```lua
function GetPalindromesUntil(max)
    local palindromes = {}
    local i = 1
    while i < max do
        if IsPalindrome(i) then
            table.insert(palindromes, i)
        end
        i = i + 1
    end
    return palindromes
end
function IsPalindrome(input)  
    local inputString = tostring(input)
    local reverse = string.reverse(inputString)
    return inputString == reverse
end

```
```cpp
class PalindromeTest : Test
{
private:
  static bool check_if_palindrome_better(const int & a)
  {
     const std::string string = std::to_string(a);
     std::string string_reverse;	
     
     for (int i = (int)(string.length()) - 1; i >= 0; i--)
	string_reverse.push_back(string[i]);

     return string == string_reverse;
  }

  static std::vector<int> get_palindromes_until(const int& pMax)
  {
     std::vector<int> palindromes;

     for (int i = 0; i < pMax; i++)
     {
        if (check_if_palindrome_better(i)) {
	    palindromes.push_back(i);
	}
     }
     
     return palindromes;
   }
	
public:
	
   explicit PalindromeTest(lua_State* state) : Test(state,"palindrome.lua"){};
	
   std::chrono::nanoseconds cpp_test(const int& pMax) 
   {
       m_cppTimer.Start();
       std::vector<int> palindromes = get_palindromes_until(pMax);
       return m_cppTimer.Stop();
   }
	
   std::chrono::nanoseconds lua_test(const int& pMax)
   {
       m_luaTimer.Start();
       lua_getglobal(m_lua, "GetPalindromesUntil");
       lua_pushnumber(m_lua, pMax);
		
       if (CheckLua(m_lua, lua_pcall(m_lua, 1,1,0)))
       {
	   lua_pushvalue(m_lua, -1);
       	   lua_pushnil(m_lua);
			
	   std::vector<int> palindromes;
			
           while (lua_next(m_lua, -2))
	   {
	       lua_pushvalue(m_lua, -2);
	       palindromes.push_back((int) lua_tonumber(m_lua,-2));
	       lua_pop(m_lua, 2);
	   }
	   
           lua_pop(m_lua, 1);
	}

        return m_luaTimer.Stop();
   }
};
```

I decided to run the test 3 different times: the first I would run 10 times, the second I would run 100 times and the last one 1000 times.
For the graphs I rounded all the values to 3 decimal places to get seconds instead of nanoseconds. 

![afbeelding](https://user-images.githubusercontent.com/72610925/233747036-cb142801-7558-42cd-ad8e-9bf03f14537d.png)

The last test seems to have a significantly higher average for Lua than the other tests, I first thought this had to with me doing other things on my laptop during the test as the test took around 20 minutes, but this doesn’t explain the fact that C++ doesn’t have this issue. 

![afbeelding](https://user-images.githubusercontent.com/72610925/233747066-fb8e66e1-f8b6-4b9e-b5c8-728198a26f7f.png)

I can however conclude from these tests that Lua is significantly worse for these kinds of tasks although I think that is fine as that isn’t really the purpose of the language.

## Objects
For my second test I wanted to use object-oriented programming in Lua as it is very common in game development. In this test I made a function that makes a set number of instances of a player object which has a number variable. In a game engine the underlying C++ code would have to have access to certain information stored in an object in Lua to use it, so I also took into account the reading of the number variable from C++.

I decided to run the test 4 different times: the first I would run 10 times, the second I would run 100 times, the third one 1000 times and the last one 10000 times. I also ran one to a million but that one encountered stack overflow issues. 

```lua
Player = {number = 0}
function Player:new(i)
    local self = setmetatable({}, Player)
    self.number = i
    return self
end
function SpawnPlayers(n)
    local players = {}
    for i = 1, n do
        newPlayer = Player:new(i*5)
        players [i] = newPlayer
    end
    return players
end
```

```cpp
class Player
{
  public:
    int number = 0;
    explicit Player(int pNumber){
      number = pNumber;
    };
};

class ObjectTest : Test
{
  public:
    explicit ObjectTest(lua_State* lua) : Test(lua, "player.lua"){};
	
    std::chrono::nanoseconds cpp_test(const int& pCount)
    {
	m_luaTimer.Start();
	std::vector<Player> players;
		
        for (int i = 0; i < pCount; i++)
	{
	   players.emplace_back(i);
	}
		
	return m_luaTimer.Stop();
    }
	
    std::chrono::nanoseconds lua_test(const int& pCount)
    {
	m_luaTimer.Start();
	lua_getglobal(m_lua, "SpawnPlayers");
	lua_pushnumber(m_lua, pCount);
		
	if (CheckLua(m_lua, lua_pcall(m_lua, 1,1,0)))
	{
	   lua_pushvalue(m_lua, -1); //-1=> objectTable;
	   lua_pushnil(m_lua); //-1 => nil, -2 => objectTable;
			
           std::vector<int> numbers;
			
	   while (lua_next(m_lua, -2)) // -1 => objectValue, -2 => objectKey, -3 => objectTable
	   {
	      if (lua_istable(m_lua, -1))
	      {
		 lua_pushnil(m_lua); // -1 => nil, -2 => objectValue, -3 => objectKey, -4 => objectTable
		
                 while(lua_next(m_lua,-2)) // -1 => varValue, -2 => varKey, -3 => objectValue, -4 => objectKey, -5 => objectTable 
		 {
		    numbers.push_back(lua_tonumber(m_lua,-1));
		    lua_pop(m_lua,1); // -1 => varKey, -2 => objectValue, -3 => objectKey, -4 => objectTable
	         }//Pops varKey
	      }
	      
              lua_pop(m_lua, 1); // -1 => objectKey, -2 => objectTable 
	   }//Pops objectKey
	   
           lua_pop(m_lua, 1); // Pops objectTable
	}
	return m_luaTimer.Stop();
    }
};
```
![afbeelding](https://user-images.githubusercontent.com/72610925/233747864-071402a7-835d-41b6-89fe-c3b306ef929c.png)

Taking the average from the 10000 times test as that one should be the most accurate, we can see that running the Lua test takes about 6.4 times as much time as the C++ test on average.

![afbeelding](https://user-images.githubusercontent.com/72610925/233747883-91fcef71-1faa-4388-96f2-fb9d65738668.png)

Lua takes about .13 seconds over something that does takes C++ about 0.02 seconds to do.
Now this could be very significant in big simulations, but I think in the context of scripting functionality for games this doesn’t matter that much as we’re talking about 10000 objects.

![afbeelding](https://user-images.githubusercontent.com/72610925/233747908-20190a5d-f774-4e53-b7a6-dc6eade4b609.png)

If we look at the 100 objects, which a more reasonable scale I would say for the use case, we get a duration of 0.000238 seconds for the C++ test and a duration of 0.0014778 seconds for the Lua test which shouldn’t matter that much.


## C++ Functions
For this last test I wanted to see how fast Lua can call C++ functions, I do this because calling underlying engine functions is crucial for making functionality. For this I decided to keep it simple and not return anything and only say how many times the function should be called. I’ll stick around 1000 times as I think most use cases will fall within that amount. I will run the test itself 100000 times to get a relatively accurate average.   

```lua
function call_cpp_function(n)
    for i = 1, n do
       cpp_function()    
    end
end
```
```cpp
int function(lua_State* pState)
{
   return 0;
}

class CPP_FunctionTest : Test
{
   public:
     explicit CPP_FunctionTest(lua_State* lua) : Test(lua, "cpp_function_test.lua")
     {
	lua_register(lua, "cpp_function", function);
     }
	
     std::chrono::nanoseconds cpp_test(const int& pTimes)
     {
	m_cppTimer.Start();
	for (int i = 0; i < pTimes; i++) function(m_lua);
	return m_cppTimer.Stop();
     }
	
     std::chrono::nanoseconds lua_test(const int& pTimes)
     {
	m_luaTimer.Start();
	lua_getglobal(m_lua, "call_cpp_function");
	lua_pushnumber(m_lua, pTimes);
	CheckLua(m_lua, lua_pcall(m_lua, 1,1,0));
	return m_luaTimer.Stop();
     }
};
```
![afbeelding](https://user-images.githubusercontent.com/72610925/233748310-2eb0adcc-aa24-476e-9a1c-b05d19f3f3b0.png)

Just like with the other tests the Lua test is significantly slower than the C++ one. Once again however I do think that this is for most game development purposes not super significant. Taking 40893 nanoseconds translates to 0.00004 seconds for 1000 C++ function calls which should be fast enough for most things.

## Conclusion
Even though Lua is considerably slower than C++ it does not really matter enough for game development, only if you start doing heavy simulations and mathematical problems via Lua you run into issues.  

