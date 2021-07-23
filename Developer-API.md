# Intro

(This section is for Java developers, if you do not know Java this section will not be useful)

As shown throughout the rest of the wiki pages and documentation, this is customizable plugin, it allows those with zero Java experience to make their dreams a reality. But the functionality of the keywords used must come from somewhere. Well, this section of the documentation will go over the keyword manager system and how to create and register your own custom keywords.

Please keep in mind that this tutorial will go over some of the internals of the plugin and could change from update to update. I will try my best to update this page accordingly and to deprecate old internals for a few updates before they are completely removed.

# Dependency

First, make a new plugin just as you normally would and add Innovative Items to your project's dependencies. If you were making your project in maven you would add this to the dependencies section of your pom.xml:

```
<dependency>
    <groupId>me.boboballoon</groupId>
    <artifactId>InnovativeItems</artifactId>
    <version>(put version of the plugin here)</version>
    <scope>system</scope>
    <systemPath>(put system path to jar here)</systemPath>
</dependency>
```

After that, add a hard depend to the Innovative Items plugin in the plugin.yml like so:

```
name: (name of plugin here)
version: (version of plugin here)
main: (full class name of main class here)
api-version: (minecraft version here)
depend: [InnovativeItems]
```

If you are unsure what a full name of a class is, [click here](https://www.tutorialspoint.com/get-the-fully-qualified-name-of-a-class-in-java).

Once that is done you can begin the process of building a new keyword. For this example, I will demonstrate below building a keyword that kills the provided target called suicide.

# Make A New Keyword

To start make a new class that extends the Keyword class:

```
public class SuicideKeyword extends Keyword {

}
```

Implement all methods and build a blank constructor:

```
public class SuicideKeyword extends Keyword {
    public SuicideKeyword() {
        super();
    }

    @Override
    protected void call(ImmutableList<Object> arguments, RuntimeContext context) {
        
    }

    @Override
    public boolean isAsync() {
        return true;
    }
}
```

# Make A New Keyword: Constructor

Let's first talk about the constructor. The keyword constructor has two arguments. The first is a string. The second is a "ExpectedArguments" vararg.

The string is the identifier of the keyword. This is how it is identified in the configuration files and how it is retrieved from the cache. Because of that, it must be unique and no other keyword that is already registered can share that name. The second argument represents all expected arguments to be provided in the configuration file. All arguments provided must implement the blank interface of "ExpectedArguments". Please do not make a new class that implements that interface as it will throw an error when the configuration files are interpreted. There are currently four classes that can be used in the constructor:

```
ExpectedTargeters: a class used to represent all the targeters that can be used in a given argument
ExpectedValues: a class used to represent all primitive data types including strings that will be parsed from the provided string in the configuration file
ExpectedManual: a functional interface used to allow any developer to parse the provided string in the configuration file to any object they like
ExpectedManualSophisticated: a wrapper class to the aforementioned ExpectedManual interface that allows support for error messages if parsing failed
```

Please use these classes to instruct the interpreter how to parse the given strings to objects that will be provided to you in the call method that will be explained in detail later in this tutorial.

```
public SuicideKeyword() {
    super("suicide", 
         new ExpectedTargeters(KeywordTargeter.PLAYER, KeywordTargeter.ENTITY));
}
```

This constructor gives the keyword the identifier of "suicide" and gives it one arguments that must be a targeter and can only be a player or entity targeter, if another targeter like block is provided, it will throw an error before you code is ever executed, so don't worry about that.

# Make A New Keyword: call() Method

The call method is where the magic happens. This is the code that is executed when the keyword is fired. The call method has two arguments that are passed into it that you can use. The first is the list of parsed arguments that were parsed based on the elements you provided in the constructor. Because you set all the values in the constructor, you know what data type each element is, meaning it is safe to cast. The second is the runtime context. This is all of the information about how the event was fired and all of the info you need is there. For the suicide keyword, it would look like this:

```
@Override
protected void call(ImmutableList<Object> arguments, RuntimeContext context) {
    KeywordTargeter rawTarget = (KeywordTargeter) arguments.get(0);
    LivingEntity target = null;

    if (rawTarget == KeywordTargeter.PLAYER) {
       target = context.getPlayer();
    }

    if (rawTarget == KeywordTargeter.ENTITY && context instanceof DamageContext) {
       DamageContext damageContext = (DamageContext) context;
       target = damageContext.getEntity();
    }

    target.setHealth(0);
}
```

# Make A New Keyword: isAsync() Method

Because abilities have the potential to impact server performance, all keywords have the option to run async. But some bukkit methods cannot run async, they will throw an error. In these cases they have to run on the main thread. If the keyword can run perfectly fine async, it is highly recommended to have this method return true. If there is no way around it and the call method must run on the main thread, return false. Because the suicide keyword is only setting health and not touching the damage method, it is possible to run this async. Because of this, I will opt to return true for this method, the example is here:

```
@Override
public boolean isAsync() {
    return true;
}
```

# Make A New Keyword: All Together

Now we have talked about all the parts of the keyword object you must implement, let's take a look at the whole thing together now:

```
public class SuicideKeyword extends Keyword {
    public SuicideKeyword() {
        super("suicide", 
             new ExpectedTargeters(KeywordTargeter.PLAYER, KeywordTargeter.ENTITY));
    }

    @Override
    protected void call(ImmutableList<Object> arguments, RuntimeContext context) {
        KeywordTargeter rawTarget = (KeywordTargeter) arguments.get(0);
        LivingEntity target = null;

        if (rawTarget == KeywordTargeter.PLAYER) {
           target = context.getPlayer();
        }

        if (rawTarget == KeywordTargeter.ENTITY && context instanceof DamageContext) {
           DamageContext damageContext = (DamageContext) context;
           target = damageContext.getEntity();
        }

        target.setHealth(0);
    }

    @Override
    public boolean isAsync() {
        return true;
    }
}
```

# Registering The Keyword

Once we have built our keyword object, now we need to register it so the Innovative Items plugin can use it. In our main class we need to override the ***onLoad method***. ***Do not put this inside the onEnable method***, as this will not load the keywords in time. Our method will look like this:

```
@Override
public void onLoad() {

}
```

Once we have overridden the method, we need to get the active instance of the keyword manager object, to do this, we can use the InnovativeItemsAPI class like so:

```
@Override
public void onLoad() {
    KeywordManager keywordManager = InnovativeItemsAPI.getKeywordManager();
}
```

Once we have the keyword manager, we need to call the registerKeywords method and initialize our keyword inside of it, in the case of the suicide keyword, it will look like this:

```
@Override
public void onLoad() {
    KeywordManager keywordManager = InnovativeItemsAPI.getKeywordManager();

    keywordManager.registerKeyword(new SuicideKeyword());
}
```

And we are done, now we can use the suicide keyword in the innovative items config files just like any other keyword!