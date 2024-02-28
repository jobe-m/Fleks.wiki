When building for Android Release the code and class names get shrunken per default to save space and performance.
This is also fine and I wouldn't change that behavior.

Now we have a problem that in the `add()` function  for systems in the SystemConfiguration there is a check for the class name.
Because class names get shrunk to only one character there is very likely the problem that two different systems get the same shorted "name". This makes the sanity check failing.

```
    fun add(system: IntervalSystem) {
        if (systems.any { it::class == system::class }) {
            throw FleksSystemAlreadyAddedException(system::class)
        }
        systems += system
```    
When running the release build we get the following exception:

```
W System.err: c.v: System 'c' is already part of the 'n0'.
```

Solution:

Add `proguard-rules.pro` file in the root of your project with following content:

```
# Do not shrink class names which implement systems in fleks
-keep public class * extends com.github.quillraven.fleks.IteratingSystem
-keep public class * extends com.github.quillraven.fleks.IntervalSystem
-keep class com.github.quillraven.fleks.WorldConfiguration
```
