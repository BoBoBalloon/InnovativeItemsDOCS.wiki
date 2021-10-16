# Intro

When I refer to functions, I refer to anything that extends the InnovativeFunction<?> class. This includes both keywords and conditions. Using the FunctionManager getter method in the api class you can not only register keywords and conditions, but check if a plugin is installed and if not, the plugin will not register the function. This allows you to make functions that only enable if a plugin is installed.

This is useful if you have a function that uses another plugins api that would throw an error if it was installed.

# Example

```
@Override
public void onLoad() {
    FunctionManager functionManager = InnovativeItemsAPI.getFunctionManager();

    Keyword keyword = null; //null for the purpose of the example, if you use null it will throw a null pointer

    functionManager.registerKeyword("WorldEdit", keyword);
}
```