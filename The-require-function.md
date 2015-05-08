On occasion, it is useful to load a class or interface programmatically, for example based upon user input. This can be achieved by calling the global `require` function. `require` takes two arguments; the name of the class or interface to be loaded and the name of a method to be called once the resource is available. This handler method will be a member of the current class.

```javascript
define(

'class My.Class',
{
	
	'public myMethod ()': function()
	{
		// ...Programatically determine className
		require(className, 'handleClassLoaded');
	},
	
	'private handleClassLoaded (string)': function(className)
	{
		// At this point, the class described by className exists
	}
	
});
```

In this example, `myMethod` determines a class to load and then provides it to the `require` function along with `handleClassLoaded`. If there is no method named `handleClassLoaded` then Picket will trigger an error. Also, `handleClassLoaded` must have a type signature which indicates it accepts a `string` and returns `undefined`. If this is not the case, Picket will trigger an error.

If all is in order, Picket will call the nominated method when the class or interface is fully loaded, providing its name.

> *By convention, handler methods begin with the word `handle`, but this is not enforced.*

## Handling via private/protected methods

In the example above, `handleClassLoaded` is designated `private` as it is not meant to be part of the class's public interface. However, the method is being triggered externally, not by a simple call from within the class. Picket understands that this is a special case, where the class has implied its consent for the method to be called. Handler methods may be `public`, `private` or `protected` provided the requiring class has privileges to call it.