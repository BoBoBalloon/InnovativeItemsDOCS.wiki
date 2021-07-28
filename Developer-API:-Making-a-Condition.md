# Intro

This section goes over making a custom condition, this tutorial assumes that you have already read the [keyword tutorial](https://github.com/BoBoBalloon/InnovativeItemsDOCS/wiki/Developer-API:-Making-a-Keyword). If you have not read the keyword tutorial, please go back and read it.

For this example, I will demonstrate below a condition that checks the gamemode of the target.

# Make A New Condition

To start make a new class that extends the Condition class:

```
public class IsGamemodeEqualToCondition extends Condition {

}
```

Implement all methods and build a blank constructor:

```
public class IsGamemodeEqualToCondition extends Condition {
    public IsGamemodeEqualToCondition() {
        super();
    }

    @Override
    protected Boolean call(ImmutableList<Object> arguments, RuntimeContext context) {
        
    }

    @Override
    public boolean isAsync() {
        return true;
    }
}
```

# Make A New Condition: Constructor

The constructor of a condition is the exact same as a keyword, if you forget the constructor of a keyword please refer back to the [keywords section](https://github.com/BoBoBalloon/InnovativeItemsDOCS/wiki/Developer-API%3A-Making-a-Keyword#make-a-new-keyword-constructor).

I will complete the constructor below:

```
public IsGamemodeEqualToCondition() {
    super("isgamemodeequalto", 
         new ExpectedManual((rawValue, context) -> Gamemode.valueOf(rawValue.toUpperCase()), "gamemode"));
}
```

# Make A New Condition: call() Method

The call() method of a condition is the exact same as the calling() method of a keyword, the only difference is that the call() method returns a boolean while the calling() method returns void. If you forget the calling() method of a keyword please refer back to the [keywords section](https://github.com/BoBoBalloon/InnovativeItemsDOCS/wiki/Developer-API%3A-Making-a-Keyword#make-a-new-keyword-calling-method).

I will complete the call() method below:

```
@Override
protected Boolean call(ImmutableList<Object> arguments, RuntimeContext context) {
   Gamemode gamemode = (Gamemode) arguments.get(0);
   return context.getPlayer().getGamemode() == gamemode;
}
```

# Make A New Condition: isAsync() Method

The condition isAsync() method is the exact same as the keyword isAsync() method. If you forget the isAsync() method of a keyword please refer back to the [keywords section](https://github.com/BoBoBalloon/InnovativeItemsDOCS/wiki/Developer-API%3A-Making-a-Keyword#make-a-new-keyword-isasync-method).

I will complete the isAsync() method below:

```
@Override
public boolean isAsync() {
    return true;
}
```

# Make A New Condition: All Together

Now we have talked about all the parts of the condition object you must implement, let's take a look at the whole thing together now:

```
public class IsGamemodeEqualToCondition extends Condition {
    public IsGamemodeEqualToCondition() {
        super("isgamemodeequalto", 
        new ExpectedManual((rawValue, context) -> Gamemode.valueOf(rawValue.toUpperCase()), "gamemode"));
    }

    @Override
    protected Boolean call(ImmutableList<Object> arguments, RuntimeContext context) {
        Gamemode gamemode = (Gamemode) arguments.get(0);
        return context.getPlayer().getGamemode() == gamemode;
    }

    @Override
    public boolean isAsync() {
        return true;
    }
```

# Registering The Condition

Registering the condition is also almost the same as registering a keyword. The only difference is that instead of using the registerKeywords() method, you must use the registerConditions() method. If you forget how to register a keyword please refer back to the [keywords section](https://github.com/BoBoBalloon/InnovativeItemsDOCS/wiki/Developer-API%3A-Making-a-Keyword#registering-the-keyword). Just like keywords, _**this method must be called on the onLoad method of your main class**_!

```
@Override
public void onLoad() {
    FunctionManager functionManager = InnovativeItemsAPI.getFunctionManager();

    functionManager.registerConditions(new IsGamemodeEqualToCondition());
}
```