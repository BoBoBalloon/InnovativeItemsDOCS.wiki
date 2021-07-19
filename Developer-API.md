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
    protected void call(List<Object> arguments, RuntimeContext context) {
        
    }

    @Override
    @Nullable
    public List<Object> load(KeywordContext context) {
        return null;
    }

    @Override
    public ImmutableList<String> getValidTargeters() {
        return ImmutableList.of();
    }

    @Override
    public boolean isAsync() {
        return true;
    }
}
```

# Make A New Keyword: Constructor

Let's first talk about the constructor. The keyword constructor has two arguments. The first is a string. The second is a boolean vararg.

The string is the identifier of the keyword. This is how it is identified in the configuration files and how it is retrieved from the cache. Because of that, it must be unique and no other keyword that is already registered can share that name. The second argument represents the amount of arguments you want. If you want two arguments, put two booleans in the vararg.  If that argument is supposed to take in a targeter, set the boolean to true, otherwise set it to false. Because you want this suicide keyword to have one argument, which is the target, all you want is one targeter, so you would do something like this:

```
public SuicideKeyword() {
    super("suicide", true);
}
```

# Make A New Keyword: load() Method

The load method is fired once every time a new keyword is initialized and put in the wrapper ActiveKeyword class. The ActiveKeyword class is used to cache the arguments of the keyword to make sure you don't have to go back to disk everytime you want to execute the keyword. The load method allows you to cache all of our arguments once so you can recycle them, because we are just using one targeter in this tutorial, the most you can parse is the keyword targeter object. It would not be possible to go further at this point because the exact target can only be determined at runtime. So you would do something like this:

```
@Override
@Nullable
public List<Object> load(KeywordContext context) {
    String[] raw = context.getContext();
    List<Object> args = new ArrayList<>();

    KeywordTargeter target = KeywordTargeter.getFromIdentifier(raw[0]);
        
    if (target == null) {
        InnovativeItemsAPI.log(LogUtil.Level.WARNING, "There is not a valid target entered on the " + this.getIdentifier() + " keyword on the " + context.getAbilityName() + " ability!");
        return null;
    }
        
    if (target != KeywordTargeter.PLAYER && target != KeywordTargeter.ENTITY) {
       InnovativeItemsAPI.log(LogUtil.Level.WARNING, "There is not a valid target entered on the " + this.getIdentifier() + " keyword on the " + context.getAbilityName() + " ability!");
       return null;
    }
        
    args.add(target);
        
   return args;
}
```

The idea here is to parse the raw targeter used and to make sure it is either a player targeter or an entity one, we want these two because they both return living entities that can be killed. If we return null, the keyword will be skipped when the ability with it is fired. When returning null or handling errors, it is suggested that you use the log methods provided in the "InnovativeItemsAPI" class to make sure that whoever is using the keyword understands their mistake.

# Make A New Keyword: call() Method

The call method is where the magic happens. This is the code that is executed when the keyword is fired. The call method has two arguments that are passed into it that you can use. The first is the list of arguments you returned in the load method. It is the exact same list so you are able to cast to the proper objects since you know what you put inside of the list in the load method. The second is the runtime context. This is all of the information about how the event was fired and all of the info you need is there. For the suicide keyword, it would look like this:

```
@Override
protected void call(List<Object> arguments, RuntimeContext context) {
    KeywordTargeter rawTarget = (KeywordTargeter) arguments.get(0);
    LivingEntity target = null;

    if (rawTarget == KeywordTargeter.PLAYER) {
       target = context.getPlayer();
    }

    if (rawTarget == KeywordTargeter.ENTITY && context instanceof DamageContext) {
       DamageContext damageContext = (DamageContext) context;
       target = damageContext.getEntity();
    }

    if (target == null) {
        InnovativeItemsAPI.log(LogUtil.Level.WARNING, "There is not a valid living entity currently present on the " + this.getIdentifier() + " keyword on the " + context.getAbilityName() + " ability! Are you sure the target and trigger are valid together?");
        return;
    }

    target.setHealth(0);
}
```

# Make A New Keyword: getValidTargeters() Method

The getValidTargeters method returns an immutable list that contains the identifiers of all the targeters that can be used for this keyword. So because in the load and call method we accept the ?player and ?entity targeters, we do something like this:

```
@Override
public ImmutableList<String> getValidTargeters() {
    return ImmutableList.of("?player", "?entity");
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
        super("suicide", true);
    }

    @Override
    protected void call(List<Object> arguments, RuntimeContext context) {
        KeywordTargeter rawTarget = (KeywordTargeter) arguments.get(0);
        LivingEntity target = null;

        if (rawTarget == KeywordTargeter.PLAYER) {
           target = context.getPlayer();
        }

        if (rawTarget == KeywordTargeter.ENTITY && context instanceof DamageContext) {
           DamageContext damageContext = (DamageContext) context;
           target = damageContext.getEntity();
        }

        if (target == null) {
            InnovativeItemsAPI.log(LogUtil.Level.WARNING, "There is not a valid living entity currently present on the " + this.getIdentifier() + " keyword on the " + context.getAbilityName() + " ability! Are you sure the target and trigger are valid together?");
            return;
        }

        target.setHealth(0);
    }

    @Override
    @Nullable
    public List<Object> load(KeywordContext context) {
       String[] raw = context.getContext();
       List<Object> args = new ArrayList<>();

       KeywordTargeter target = KeywordTargeter.getFromIdentifier(raw[0]);
        
       if (target == null) {
           InnovativeItemsAPI.log(LogUtil.Level.WARNING, "There is not a valid target entered on the " + this.getIdentifier() + " keyword on the " + context.getAbilityName() + " ability!");
           return null;
       }
        
       if (target != KeywordTargeter.PLAYER && target != KeywordTargeter.ENTITY) {
          InnovativeItemsAPI.log(LogUtil.Level.WARNING, "There is not a valid target entered on the " + this.getIdentifier() + " keyword on the " + context.getAbilityName() + " ability!");
          return null;
       }
        
       args.add(target);
        
       return args;
    }

    @Override
    public ImmutableList<String> getValidTargeters() {
        return ImmutableList.of("?player", "?entity");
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