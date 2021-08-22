## RandomInt
### This method works similar to Random.Next. It will generate a random integer that can include the minimum parameter and the maximum parameter.

### Syntax:
```
Number.RandomInt(int minimum, int maximum);
```



## RandomDouble
### This method works the same as Random.NextDouble. It will generate a random double between 0 and 1.

### Syntax:
```
Number.RandomDouble();
```



## RandomNumber
### This method will return a ulong, so conversion to an ideal type is necessary. It will generate a random number with the a specified length.

### Syntax:
```
Number.RandomNumber(int digits);
```

### ⚠️Warning: This method uses loops dependent on the number of digits, so be mindful of the number length you want generated.⚠️



## EvenOrOdd
### This method will return a string equal to "even" if the integer parameter is even, and "odd" if the integer is odd.

### Syntax:
```
Number.EvenOrOdd(int number);
```