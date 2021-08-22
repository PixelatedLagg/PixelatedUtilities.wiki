## KeyHasValue
### This feature is one of the reasons I made PixelatedUtilities. Anyways, this method will require a dictionary of any type, with at least 1 keyvaluepair. It will return an object of the key, so conversion to the original key type is necessary. 

### Syntax:
```
dictionary.KeyHasValue(value);
```

### ⚠️Warning: This feature is in beta, so you might experience bugs while using. Additionally, this method currently uses foreach as a workaround for converting generic types, so be cautious when using dictionaries with many keyvaluepairs.⚠️



## RandomPair:
### This method will return a random keyvaluepair from a dictionary of any type. It requires a dictionary of any type, with at least 1 keyvaluepair.

### Syntax:
```
dictionary.RandomPair();
```



## ValueSum:
### This method returns the sum of all values in the dictionary. It requires a dictionary with a numeric value type, and at least 2 keyvaluepairs.

### Syntax:
```
dictionary.ValueSum();
```

### ⚠️Warning: This method uses foreach for adding, so be mindful when using dictionaries with many keyvaluepairs. However, the performance should be a lot better than using KeyHasValue.⚠️
