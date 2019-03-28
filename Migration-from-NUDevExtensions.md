Here are some things to keep in mind when migrating.

## There are no components
NUDevExtensions offered components. For example, to get all children of an object, you would use:
```c#
GameObjEngine goe = new GameObjEngine();
GameObject[] children = goe.GetAllChildren(someObject);
```
PlusSharp offers extension methods instead. The above example will become:
```c#
GameObject[] children = someObject.GetAllChildren();
```

## It is not one script
NE can be imported by just downloading one script and placing it into Assets.

On the other hand, PS can only be imported by installing the Unity package.

## The extensions are different
NE and PS offer completely different extensions.

However, I am thinking of adding the best of NE into PS.