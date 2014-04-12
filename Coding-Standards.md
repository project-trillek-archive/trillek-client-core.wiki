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