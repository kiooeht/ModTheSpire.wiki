**For overriding private methods from a superclass.**

Normally it is impossible to override a private method of a superclass:
```Java
class A
{
    public void foo() {}

    protected void bar() {}

    private void baz(int i) {}
}

class B extends A
{
    // Good
    @Override
    public void foo() {}

    // Good
    @Override
    protected void bar() {}

    // Error
    @Override
    private void baz(int i) {}
}
```

But `SpireOverride` allows you to:
```Java
class A
{
    private void baz(int i) {}
}

class B extends A
{
    // Good
    @SpireOverride
    protected void baz(int i) {}
}
```

If you want to call the super version of the `SpireOverride` method, use `SpireSuper.call`:
```Java
@SpireOverride
protected void baz(int i)
{
    // Error
    super.baz(i + 1);
    // Use SpireSuper instead
    SpireSuper.call(i + 1);
}
```