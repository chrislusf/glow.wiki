Map() and Filter() are the very basic parts of MapReduce.

In Glow, the input types are always user specified. Now we assume input types is Value, or (Key, Value)

# Filter()

Filter() accepts:
```
 func(Value) bool
 func(Key, Value) bool
 func(Key, leftValue, rightValue) bool    // invoke on outputs from Join()
 func(Key, leftValues, rightValues) bool  // invoke on outputs from CoJoin()
```

# Map()
Map() accepts 2 groups of functions. One is using function return values as output, the other is outputting to channels.

Normal function return:
```
 func(Value) NewValueType
 func(Key, Value) NewValueType
 func(Key, Value) (NewKeyType, NewValueType)
 func(Key, leftValue, rightValue) (NewKeyType, NewValueType)    // invoke on outputs from Join()
 func(Key, leftValues, rightValues) (NewKeyType, NewValueType)  // invoke on outputs from CoJoin()
```

On other frameworks, you can flatten outputs via flatMap(). In Glow, we can just use channels as a way to emit zero or multiple values from one value.

Output through channel, 
```
 func(Value, chan NewValueType)
 func(Key, Value, chan NewValueType)
 func(Key, Value, chan flow.KeyValue)  // flow.KeyValue is defined by Glow. Not user specified.
```


