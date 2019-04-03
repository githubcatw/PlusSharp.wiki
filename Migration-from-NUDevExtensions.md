Here are some things to keep in mind when migrating.

## There are no components
NUDevExtensions offered components. For example, to get all children of an object, you would use:
```c#
Logging lg = new Logging();
GameObject[] children = lg.GetAllChildren(someObject);
```
PlusSharp offers extension methods instead. The above example will become:
```c#
GameObject[] children = someObject.GetAllChildren();
```

## It is not one script
NE can be imported by just downloading one script and placing it into Assets.

On the other hand, PS can only be imported by installing the Unity package.