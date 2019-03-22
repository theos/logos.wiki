Logos is a component of the Theos development suite that allows method hooking code to be written easily and clearly, using a set of special preprocessor directives.

## Top Level

The directives in this category should not exist within a group/hook/subclass block. An exception is [%hookf](#hookf) which can exist in a [%group](#group) block.

### %config

```logos
%config(Key=Value);
```

Set a logos configuration flag.

#### Configuration Flags

<table>
	<tr>
		<th>Key</th>
		<th>Values</th>
		<th>Notes</th>
	</tr>
	<tr>
		<td rowspan="2">generator</td>
		<td>MobileSubstrate</td>
		<td>generate code that uses <a href="http://www.cydiasubstrate.com/" title="MobileSubstrate">MobileSubstrate</a> for hooking.</td>
	</tr>
	<tr>
		<td>internal</td>
		<td>generate code that uses only internal Objective-C runtime methods for hooking.</td>
	</tr>
	<tr>
		<td rowspan="3">warnings</td>
		<td>none</td>
		<td>suppress all warnings</td>
	</tr>
	<tr>
		<td>default</td>
		<td>non-fatal warnings</td>
	</tr>
	<tr>
		<td>error</td>
		<td>make all warnings fatal</td>
	</tr>
	<tr>
		<td>dump</td>
		<td>yaml</td>
		<td>dump the internal parse tree in YAML format</td>
	</tr>
</table>

### %hookf

```logos
%hookf(rtype, symbolName, args...) { /* body */ }
```

Generate a function hook for the function named `symbolName`. Use a string literal in place of `symbolName` if the symbol should be dynamically looked up.

```logos
// Given the function prototype (only add it yourself if it's not declared in an included/imported header)
FILE *fopen(const char *path, const char *mode);

// The hook is thus made
%hookf(FILE *, fopen, const char *path, const char *mode) {
    puts("Hey, we're hooking fopen to deny relative paths!");
    if (path[0] != '/') {
        return NULL;
    }
    return %orig; // Call the original implementation of this function
}

// functions can also be looked up at runtime, if, for example, the function is in a private framework
%hookf(BOOL, "_MGGetBoolAnswer", CFStringRef string) {
    if (CFEqual(string, CFSTR("StarkCapability"))) {
        return YES;
    }
    return %orig;
}

```

### %ctor

```logos
%ctor { /* body */ }
```

Generate an anonymous constructor (of default priority). This function is executed after the binary is loaded into memory. `argc`, `argv`, and `envp` are implicit arguments so they can be used as they would be in a `main` function.

### %dtor

```logos
%dtor { /* body */ }
```

Generate an anonymous deconstructor (of default priority). This function is executed before the binary is unloaded from memory. `argc`, `argv`, and `envp` are implicit arguments so they can be used as they would be in a `main` function. 

## Block level

The directives in this category open a block of code which must be closed by an %end directive (shown below). These should not exist within functions or methods.

### %group

```logos
%group Groupname
```

Begin a hook group (for conditional initialization or code organization) with the name `Groupname`. All ungrouped hooks are in the implicit "_ungrouped" group.

Cannot be inside another [%group](#group) block.

Grouping can be used to manage backwards compatibility with older code:

```logos
%group iOS8
%hook IOS8_SPECIFIC_CLASS
    // your code here
%end // end hook
%end // end group ios8

%group iOS9
%hook IOS9_SPECIFIC_CLASS
    // your code here
%end // end hook
%end // end group ios9

%ctor {
    if (kCFCoreFoundationVersionNumber > 1200) {
        %init(iOS9);
    } else {
        %init(iOS8);
    }
}
```

### %hook

```logos
%hook Classname
```

Open a hook block for the class named `Classname`.

Can be inside a [%group](#group) block.

Here's a trivial example:

```logos
%hook SBApplicationController
- (void)uninstallApplication:(SBApplication *)application {
    NSLog(@"Hey, we're hooking uninstallApplication:!");
    %orig; // Call the original implementation of this method
}
%end
```

### %new

```logos
%new
%new(signature)
```

Add a new method to a hooked class or subclass by adding this directive above the method definition. signature is the Objective-C type encoding for the new method; if it is omitted, one will be generated.

Must be inside a [%hook](#hook) or [%group](#group) block.

Here's a common example:

```logos
%new
- (void)handleTapGesture:(UITapGestureRecognizer *)gestureRecognizer {
    NSLog(@"Recieved tap: %@", gestureRecognizer);
}
```

### %subclass

```logos
%subclass Classname: Superclass <Protocol list>
```

Subclass block - the class is created at runtime and populated with methods. ivars are not yet supported (use associated objects). The [%new](#new) specifier is needed for a method that doesn't exist in the superclass. To instantiate an object of the new class, you can use the [%c](#c) operator.

Can be inside a [%group](#group) block.

Here's an example:

```logos
%subclass Classname : NSObject

%property (nonatomic, retain) NSString * someValue;

- (id)init {
    if ((self = %orig)) {
        [self setSomeValue:@"value"];
    }
    return self;
}

%end

%ctor {
    Classname *myObject = [[%c(Classname) alloc] init];
    NSLog(@"myObject: %@", [myObject someValue]);
}
```

### %property

```logos
%property (nonatomic|assign|retain|copy|weak|strong|getter|setter) Type name;
```

Add a property to a [%subclass](#subclass) just like you would with @property to a normal Objective-C subclass as well as adding new properties to existing classes within [%hook](#hook).

Must be inside a [%subclass](#subclass) or [%hook](#hook) block.

### %end

```logos
%end
```

Close a group/hook/subclass block.

## Function level

The directives in this category should only exist within a function block.

### %init

```logos
%init;
%init([<class>=<expr>, …]);
%init(Group[, [+|-]<class>=<expr>, …]);
```

Initialize a group (or the default group). Passing no group name will initialize "_ungrouped", and passing `class=expr` arguments will substitute the given expressions for those classes at initialization time. The `+` sigil (as in class methods in Objective-C) can be prepended to the classname to substitute an expression for the metaclass. If not specified, the sigil defaults to `-`, to substitute the class itself. If not specified, the metaclass is derived from the class. The class name replacement is specially useful for classes that contain characters that can't be used as the class name token for the [%hook](#hook) directive, such as spaces and dots.

Example:

```logos
%hook Classname
- (id)init {
    return %orig;
}
%end

%ctor {
    %init(Classname=objc_getClass("class with spaces in the name"));
}
```

### %c

```logos
%c([+|-]Class)
```

Evaluates to `Class` at runtime. If the `+` sigil is specified, it evaluates to MetaClass instead of Class. If not specified, the sigil defaults to `-`, evaluating to Class.

### %orig

```logos
%orig
%orig(args, …)
```

Call the original hooked method. Doesn't work in a [%new](#new)'d method. Works in subclasses, strangely enough, because MobileSubstrate will generate a super-call closure at hook time. (If the hooked method doesn't exist in the class we're hooking, it creates a stub that just calls the superclass implementation.) `args` is passed to the original function - don't include `self` and `_cmd`, Logos does this for you.

#### &%orig

```logos
&%orig
```

Get a pointer to the original function or method. Return type is `void (*)(id, SEL[, arg types])`

Examples:

```logos
// Call from outside hooked method:
void (*orig_Classname_start)(id, SEL) = nil;

void doStuff(id self, SEL _cmd) {
    if (self && orig_Classname_start) {
        orig_Classname_start(self, _cmd);
    }
}

%hook Classname
- (void)start {
    %orig;
    orig_Classname_start = &%orig;
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, 1 * NSEC_PER_SEC), dispatch_get_main_queue(), ^{
        doStuff(self, _cmd);
    });
}
%end

// Call with another object
%hook Classname
- (int)add:(int)a to:(int)b {
    int (*_orig)(id, SEL, int, int) = &%orig;
    Classname * myObject = [Classname new];
    int r = _orig(myObject, _cmd, 1, 2);
    [myObject release];
    return r;
}
%end
```

Real world example at [PreferenceLoader](https://github.com/DHowett/preferenceloader/blob/master/prefs.xm#L237-L263)

### %log

```logos
%log;
%log([(<type>)<expr>, …]);
```

Dump the method arguments to syslog. Typed arguments included in `%log` will be logged as well.
