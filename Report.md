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




