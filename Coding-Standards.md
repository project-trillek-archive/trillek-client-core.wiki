Root namespace: `trillek`

### Indentation

* Indentation: 4 spaces
* Avoid that the length of a line be more that 80 characters.
* Lines with more length that 120 characters are forbidden.
* Bracket Location:
```
    if (x < 0) {
        puts("Negative");
        negative(x);
    }
    else {
        puts("Non-negative");
        nonnegative(x);
    }
```
* Switch:
```
switch (suffix) {
case 'G':
case 'g':
{
    // new scope
}
    break;
case 'M':
default:
    break;
}
```
* Namespaces :
```
namespace Galaxy {
namespace Jupiter {

static const int IM_IMPORTANT = 32;

class Foo {
public:
    int x;
    ...
private:
    int i;
    ...
};
...

} // End of namespace Jupiter
} // End of namespace Galaxy

```

### Naming
***NOTE***: This points are yet in discussion
  * Classes: Capital
  * Variables: camelCase meaningful and not terribly verbose
  * Functions: CapitalCamelCase and _ to separate phrases
  * Constants: Capital and _ to separate words like : PI or DESTRUCTION_RATIO

### Comments
We are going to use Doxygen, so we follow his style of comments. The most important is a short descriptive text of the class/struct/attribute. Entries for parameters or detailed description are recommendable, in special if is doing something complex.
 * Functions & methods :
```
/**
 * \brief Returns a resource with the specified name.
 *
 * Bla bla bla bla bla bla bla ... (Optional detailed description)
 * \param[in] const std::vector<Property> &properties The creation properties for the resource.
 * \return bool True if initialization finished with no errors.
 */
```
or
```
/** \brief Remove and get a reference of an element
 * 
 * Bla bla bla bla bla bla bla ... (Optional detailed description)
 * \param key const K& the key of the element
 * \param element T& a non-const reference that will contain the element
 * \return bool true if removed, false otherwise
 */
```
or
```
/// \brief Remove and get a reference of an element
/**
 * Bla bla bla bla bla bla bla ... (Optional detailed description)
 * \param key const K& the key of the element
 * \param element T& a non-const reference that will contain the element
 * \return bool true if removed, false otherwise
 */
```
* For class tributes, constants, static vars, and global variables (ouch!) :
```
static const double PI = 3.1416f; /// PI constant

static const double PI2 = 2* PI;  /// 2*PI constant

static bool UbberFlag;     /// Ubber important flag
                           /// (Optional detailed description) Allows to know when we need to change the 
                           /// polarity of the neutron beam in the dilithium chamber.
```
### Pointers
Whenever you need pointers, use `std::unique_ptr` in most cases, `std::shared_ptr` only when necessary and raw pointers only when it is required.

### Variables and Constants
Avoid the usage of global variables. Also try to avoid the usage of preprocessor constants, instead use `static const` variables for constants as they are more safe because have type.

When you define a pointer or a reference, try to keep the * or & next to the type and not the name. 

### Header files
We use `.hpp` extension and we are using `#ifndef` guards to protect him. Also, we recommend putting a header comment block like this, just after the guards and before any `#include`:
```
/**
* \brief Module that handles the neutrons in the dilithium chamber
* \file Neutrons.h
* \copyright License
*
*/
```

### Source files
We use `.cpp` extension.

### Included files
For included files that only contains data ( [Carmack's trick](http://stackoverflow.com/a/1662202/770931)), we recommend using extension `.inc` and add a header comment explaining what data contains these file.

### Specialized template member functions

Templatizing a member function is common, but specializing it for fixed parameter values and using the specialized functions needs some tricks. Here an example using a templated function MyClass::MyFunction():

+ Put the template declaration and optional default implementation in the class in the header file `MyClass.hpp`:
```
class MyClass {
    template<class T> void Myfunction();
}
```
+ Put the specialized functions in `MyClassTemplates.cpp`:
```
#include "MyClass.hpp"
template<> void MyClass::MyFunction<MyType1>() {...}
template<> void MyClass::MyFunction<MyType2>() {...}
```
+ Put the `extern` declaration in `MyClassTemplates.h`:
```
#include "MyClass.hpp"
extern template void MyClass::MyFunction<MyType1>();
extern template void MyClass::MyFunction<MyType2>();
```
+ Include `MyClassTemplates.hpp` wherever the specialized functions are used, but **do not include it in `MyClassTemplates.cpp`** as you would normally do.