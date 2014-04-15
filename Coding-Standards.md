Root namespace: `trillek`

* Indentation: 4 spaces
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
* Naming:
  * Classes: Capital
  * Variables: camelCase meaningful and not terribly verbose
  * Functions: CapitalCamelCase and _ to separate phrases

* Comments :
```
    /// A normal member taking two arguments and returning an integer value.
    /**
     *\param a an integer argument.
     *\param s a constant character pointer.
     *\return The test results
     *\sa Test(), ~Test(), testMeToo() and publicVar()
     */
    int TestMe(int a,const char *s);
```
or ?
```
    //! A pure virtual member.
    /*!
     *\sa testMe()
     *\param c1 the first argument.
     *\param c2 the second argument.
     */
    virtual void TestMeToo(char c1,char c2) = 0;
```
* Whenever you need pointers, use `std::unique_ptr` in most cases, `std::shared_ptr` only when necessary and raw pointers only when it is required.

### Specialized templated member functions

Templatizing a member function is common, but specializing it for fixed parameter values and using the specialized functions needs some tricks. Here an example using a templated function MyClass::MyFunction():

+ Put the template declaration and optional default implementation in the class in the header file `MyClass.h`:
```
class MyClass {
    template<class T> void Myfunction();
}
```
+ Put the specialized functions in `MyClassTemplates.cpp`:
```
#include "MyClass.h"
template<> void MyClass::MyFunction<MyType1>() {...}
template<> void MyClass::MyFunction<MyType2>() {...}
```
+ Put the `extern` declaration in `MyClassTemplates.h`:
```
#include "MyClass.h"
extern template void MyClass::MyFunction<MyType1>();
extern template void MyClass::MyFunction<MyType2>();
```
+ Include `MyClassTemplates.h` wherever the specialized functions are used, but **do not include it in `MyClassTemplates.cpp`** as you would normally do.