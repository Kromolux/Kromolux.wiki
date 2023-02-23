How to use initializer_list in the constructor?
```CPP
template<typename T>
class something
{
    std::vector<T> container;
  public:
    something(void) {} // default constructor
    something(std::initializer_list<T> li) : container (li.begin(), li.end()) {} // list constructor
    something(const something & rhs) : container (rhs.container) {} // copy constructor
    something(something && rhs) noexcept : container (std::move(rhs.container)) {} // move constructor
    ~something() {} // destructor

    something & operator = (const something & rhs) // copy assignment operator
    {
      if (this != &rhs)
      {
         this->~something();
         new (this) something(rhs);
      }  
      return (*this);
    }

    something & operator = (something && rhs) noexcept // move assignment operator
    {
      if (this != &rhs)
      {
         this->container = std::move(rhs.container);
      }  
      return (*this);
    }
};
```

How to use Lampda expressions?
* `[ capture-list ] ( parameters )`
 * `mutable (optional)`
 * `constexpr (optional)`
 * `noexcept (optional)`
 * `-> return type (optional)`
 * `{ body }`

```CPP
#include <iostream>

int main(void)
{
  int x = 5;
  int y = 3;

  auto myLampda = [&x] (int &y) -> int
  {
    return (x + y);
  };

  printf("The sum of x and y equals = %i\n", myLampda(y));
  return (0);
}
```
`The sum of x and y equals = 8`

How to protect a template for being used with valid datatypes only?
* `requires in template`
```CPP
template<typename T>
requires std::integral<T> || std::floating_point<T>
T arg42(const T &arg)
{
  return (arg + 42);
}
```
* `requires concept in template`
```CPP
template<typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;

template<typename T>
requires Numeric<T>
...
```
* `concept in template declaration`
```CPP
...
template<Numeric T>
...
```