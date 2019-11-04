You can add more custom units and function via fcal api

## Custom units

You can add new unit type to existing Unit using its unit ID, for that you need to provide ratio to its base unit ratio, in this case it will be seconds.

Ratio of base unit type usually is 1 scalar value .

```js
Fcal.UseUnit(
  new Unit(Unit.TIMEID, 2592000, "month", ["month", "months"])
    .Singular("month")
    .Plural("months")
);
```

We can also set singular and plural of unit type for value formatting

To add new Unit

```js
const units = [];

units.push(
  new Unit("CONTENT", 1, "char", ["char", "chars"])
    .Singular("character")
    .Plural("characters")
);
units.push(
  new Unit("CONTENT", 5, "word", ["word", "words"])
    .Singular("word")
    .Plural("words")
);
units.push(
  new Unit("CONTENT", 100, "page", ["page", "pages"])
    .Singular("page")
    .Plural("pages")
);

Fcal.UseUnits(unit);
```

## Custom functions

You can add new function to fcal using UseFunction. You need to provide function name , no of arguments it will take and function body

Function body will take two arguments, env is environment of fcal through which you can get local variables and other functions. Args will give access to function arguments

```js
const func = function(env, args) {
  return Type.BNumber.New(math.random() * args[0]);
};
Fcal.UseFunction("random", 1, func);
```

Return type of the function should always be Fcal.Type

> Use `-1` to specify no limit on number of arguments the function will take
