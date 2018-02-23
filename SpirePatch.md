SpirePatch allows mods to patch their own code into Slay The Spire. When loading a mod, ModTheSpire searches through ever class in the mod for any that have the `SpirePatch` annotation. For each method you want to patch with your mod, you must create a new class and annotate it with `SpirePatch`.

ModTheSpire currently supports the follow patch types:
* [Prefix](#prefix)
* [Postfix](#postfix)
* [Insert](#insert)
* [Instrument](#instrument)
* [Replace](#replace)
* [Raw](#raw)

## General Rules

* A patch class must be a __public static__ class.
* A patch method must be a __public static__ method.
* Use the `@SpirePatch` annotation on the patch class.
* Patch methods are passed all the arguments of the original method as well as the instance if original method is not static (instance first, then parameters).
* You __cannot__ use a type you want to patch as a parameter type, doing so will render the type unpatchable and ModTheSpire will be unable to patch the game properly. Instead substitute `Object` as the parameter type and cast it inside the patch method if necessary.

```Java
// By using AbstractPlayer as a parameter type, both your mod and any other mods loaded alongside
// your mod become unable to patch AbstractPlayer and the game will crash before loading if any patches
// to AbstractPlayer are applied
public static void [PatchMethod](..., AbstractPlayer p, ...) { ... }
// Instead substitute Object for any game types
public static void [PatchMethod](..., Object p, ...) { ... }
```

```Java
public static void [PatchMethod](Object __obj_instance, [parameters]...) { ... }
```

### @SpirePatch Parameters

* __cls__ Defines the class that contains the method to be patched. Must be the complete class path and class name.
* __method__ Defines the method to be patched.
  * Use `"ctor"` to target a constructor.
  * Use `"<staticinit>"` to target a static initializer.
* __paramtypes__ Defines the parameter types of the method to be patched (only necessary if multiple methods with the same name exist). Type names must be complete class path and class name.

```Java
@SpirePatch(
	cls="com.megacrit.cardcrawl.helpers.CardLibrary",
	method="addRedCards",
	paramtypes={}
)
public static class ExamplePatch
{
	...
}
```

### Patching Order

Patches are applied first in order of type, then in order of mod. Patch type is ordered: Insert, Instrument, Replace, Prefix, Postfix, Raw. This means all Insert patches will be applied before any Instrument patches are applied, and so on. If two or more mods are loaded and define patches of the same type, those patches will be loaded in the order the mods were ordered in the launcher. If a single mod defines multiple patches of the same type, they will be applied in an arbitrary order.

## Prefix

Prefix patching inserts a call to your `Prefix` method at the start of the method you are patching.

```Java
public static void Prefix(Object __obj_instance)
{
	...
}
```

## Postfix

Postfix patching inserts a call to your `Postfix` method at the end of the method you are patching. Postfix patches can also change the return value of the patched method. You can do this by adding a return value to your `Postfix` method. If you also add another parameter as the first parameter to your `Postfix` method of the same type as your `Postfix` returns, you will be passed the original return value of the patched method.

```Java
public static void Postfix(Object __obj__instance)
// or
public static Object Postfix(Object __result, Object __obj_instance)
{
	((ArrayList<String>)__result).add("Example Card");
	return __result;
}
```

## Insert

Insert patching inserts a call to your `Insert` method in middle of the method you are patching. An `Insert` method must be accompanied by the @SpireInsertPatch.

### @SpireInsertPatch Parameters

Either `loc` or `rloc` _must_ be given. The patch method will be called directly before the line number specified. You can find the line numbers by using a java decompiler. [JD-GUI](https://github.com/java-decompiler/jd-gui/releases) seems to work best for getting correct line numbers. If JD-GUI can't decompile a class, use [Luyten](https://github.com/deathmarine/Luyten/releases) and turn on debug line numbers (Settings > Show Debug Line Numbers). The line numbers you want appear as comments at the start of each line in Luyten (ex: `/*SL:27*/`).

Example, with `loc=121`:

```Java
120:  System.out.println("A");
      // Code inserted here
121:  System.out.println("A");
122:  System.out.println("A");
```

* __loc__ Defines the absolute line number to insert at, absolute to the file.
* __rloc__ Defines the line number to insert at, relative to the start of the method to be patched.
* __localvars__ Used to capture any local variables and pass them to the patch method. Captured variables are passed as arguments, appearing the in parameter list after the original method's parameters.

```Java
@SpireInsertPatch(
	loc=123,
	localvars={"example"}
)
// or
@SpireInsertPatch(
	rloc=4,
	localvars={"example"}
)
public static void Insert(Object __obj_instance, String param1, String param2, int example)
{
	...
}
```

## Instrument

Instrument patching is much more powerful that the previous types of patching, but also more complex. Instrument patching gives you more access to javassist's API, allowing you to alter code in the method you are patching. For example, removing or replacing all method calls inside the method you are patching. See the javassist tutorial and documentation:
https://jboss-javassist.github.io/javassist/tutorial/tutorial2.html#alter

```Java
import org.javassist.expr.ExprEditor;

public static ExprEditor Instrument()
{
	return new ExprEditor() {
		...
	};
}
```

## Replace

A Replace patch will completely replace a method with your own. None of the original method's code will be called, calling your replace patch's code instead.
For example, the following patch will replace the method body of `CardLibary.getCardList`:

```Java
@SpirePatch(
    cls="com.megacrit.cardcrawl.helpers.CardLibrary",
    method="getCardList"
)
public class GetCardList
{
    public static Object Replace(Object objType)
    {
        ...
    }
}
```

**Note** Because of the order patches are applied, Replace patching a method will override any Insert or Instrument patches on the same method.

## Raw

Raw patches give you access to the underlying Javassist API to make lower-level changes. This gives you must more flexibility in the changes you can make.

Raw patches are passed the `CtBehavior` object for the method you're patching. It is then up to you to use the Javassist API to make any changes you want. Starting places to learn Javassist: [CtBehavior](https://jboss-javassist.github.io/javassist/html/javassist/CtBehavior.html) and [Javassist tutorial](https://jboss-javassist.github.io/javassist/tutorial/tutorial2.html#alter).

```Java
public static void Raw(CtBehavior ctMethodToPatch)
{
    ...
}
```

## @ByRef

ByRef allows you to receive parameters to your patch method by-reference. ByRef parameters are encapsulated inside a single element array.

* ByRef works on [Prefix](#prefix) and [Insert](#insert) patches.
* ByRef only works on [Insert](#insert) patches on captured local variables, not patched method parameters.

```Java
// Parameter i is of type int, when using @ByRef, it is passed as int[]
public static void Prefix(@ByRef int[] i, float f)
{
	i[0] = 14; // i will be changed outside this method
	f = 3.14;  // f will NOT be changed outside this method
}
```

When using ByRef on a parameter of type `Object` that was not originally of type `Object`, you must use the `type` parameter to specify the original type of the parameter. The `type` string must be the fully qualified class name, unless it is from the `com.megacrit.cardcrawl` package, in which case you can leave off `com.megacrit.cardcrawl`.

```Java
@SpireInsertPatch(loc=14, localvars={"p"})
// localvar 'p' is of type AbstractPlayer
public static void Insert(@ByRef(type="com.megacrit.cardcrawl.characters.AbstractPlayer") Object[] p) { ... }
// Or leave off com.megacrit.cardcrawl
public static void Insert(@ByRef(type="characters.AbstractPlayer") Object[] p) { ... }
```