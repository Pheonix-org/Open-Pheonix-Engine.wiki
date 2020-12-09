# Command Line Interface

The CLI is a useful and powerful tool for polling status or modifying values at runtime. Learning the basics of how it works now will be greatly beneficial to you as you develop.

Once you understand how it works, you can easily create your own instructions to manually control, view, or debug features of your game.

To begin, let's boot OPEX back up. Run your client class, or if you haven't created one yet run `backend.runtime.environment.OPEXPresentation`.

Studying the console, we can see the engine go through it's startup routine. You'll notice that one of the first threads to start is the console, which prompts you to use `help` and `list` to get started.

> _nb_ : The console is most readable when displayed in a wide view port.
> 
> This prevents line wrap-around.

## General format

OPEX console instructions are executed with tokens typed in the following format :

```
	[instruction] [switch] [parameter(s)]
```

Where a(n)
* __instruction__ : Is the console 'program' to access. Generally, instructions control a single system, but can do so in many ways by containing different switches.
* __switch__ : Is an action that can be performed on the system identified by the instruction. i.e `pool keys`, `pool peek` & `pool poke`.
* __parameter__ : is a primitive value that can be interpreted by the specified switch. Examine help strings to view what parameters a switch can accept.

For best ease of use, always keep instructions and switches in lower case.
> _issue_ : this may not be an issue soon ([Issue #16](https://github.com/Pheonix-org/Open-Pheonix-Engine/issues/16))

> Help string parameter format can be found below, under Help.

### DEFAULT switch
Some instructions may contain a `DEFAULT` switch. These are actions that will be performed if no switch name is provided by the user.

You can see this in action by executing `help` with no switch. `help` has a `DEFAULT` switch which executes `help help` in the console.

If enabled via the constructor argument `defaultIfNull`, `DEFAULT` will also be used if the value in the `[switch]` position does not match any swtich; In this case, the value will instead be interpreted as a parameter for `DEFAULT`.

> _nb_ : The name '`DEFAULT`' should never be hard coded. Instead, use `Switch.DEFAULT_SWITCH_NAME`


## Useful instructions
Following is a list of default engine instructions that're useful to know you way around.

### `help` 
`help` produces fully rendered help strings for a specified instruction.

Invoked simularly to the unix `man`, `help [instruction name]` will dump the help string not only for an instruction, but also all of it's switches.

```
help list
[OPEX] [CONSOLE] ======================= list instruction =======================
		list : Lists all pooled instruction
		======================= list's Switches =======================
		DEFAULT : as above.
		verbose : Prints help for every instruction.
```
### Help String Parameter Format

After many switches, you'll often see a block of parameters surrounded in `[]`. __These depict the arguments a switch accepts.__

The format is:
```
name : type[?|!]
```
Where 
> * ? : Parameter is optional.
> * ! : Parameter is required.

For example,
`
kill : Kills a thread by name [name : String!]
`
tells us that a switch named `kill` accepts a parameter called `name`, which is a String, and is required.

Some switches may take multiple arguments; These're comma delimited:

``` 
peek : Displays a key's value from a specified pool that uses strings as keys. [pool name : String!, key : String!]
```
Rarely, you may see a collection of tokens being used on the same parameter, such as in the `engine halt` switch:
```
[Halt message : String[<=100]?]
```
This switch is an optional collection of less than or equal to 100 string tokens, which the switch will combine together to form a halt message sentence; Which looks like this:
```
engine halt this is a halt message.
[@Warn] Thread says Engine is shutting down. [ENGINE_SHUTDOWN_REQUEST] this is a halt message. 
```
> _pro tip_ : When creating an instruction, you can easily combine an array of parameter argument tokens into a string using `Console.tokesToString(args)`!

> _nb_ : Parameters are not rendered automatically. They must be manually typed into help strings when instructions are created. Make sure you remember to add them when making your own.


### `list`
Briefly lists all of the commands that're currently available.

```
list
[OPEX] [CONSOLE] thread : Controls OPEX's thread manager
[OPEX] [CONSOLE] clear : Writes 100 blank lines to the console
...
...
```

> _nb_ : Using the `verbose` switch produces fully rendered help strings for all instructions, and all switches. i.e :
```
list verbose
[OPEX] [CONSOLE] ======================= thread instruction =======================
		thread : Controls OPEX's thread manager
		======================= thread's Switches =======================
		DEFAULT : Lists all threads controlled by OPEX
		kill : Kills a thread by name [name : String!]
				 
[OPEX] [CONSOLE] ======================= clear instruction =======================
		 clear : Writes 100 blank lines to the console
		 ======================= clear's Switches =======================
		 DEFAULT : as above.
...
...
```

### `reflect`
Possibly the most powerful instruction, reflect can view, `peek`, or edit, `poke`, all accessible fields within the virtual machine.
Even fields that're private.

It's main use is viewing or changing a variable in your game when there's no other way to access it - without having to close or restart.

#### Peeking
Peeking can evaluate any object instance or value to the console as a string. 

Learn about `java.lang.Object#toString` to better understand how objects are evaluated as strings.
```
reflect peek com.shinkson47.opex.backend.runtime.environment.OPEX GameSuper
[OPEX] [CONSOLE] com.shinkson47.opex.backend.runtime.environment.OPEXPresentation@31141540
```

#### Poking

Currently, poking is only supported on fields of type `String`, `Integer`, and `Boolean`.

For comparisson, i'll start by `peek`ing at OPEX#isRunning.
```
reflect peek com.shinkson47.opex.backend.runtime.environment.OPEX isRunning
[OPEX] [CONSOLE] true
```
Okay, It's true! Now i'll `poke` it to `false`.

```
reflect poke com.shinkson47.opex.backend.runtime.environment.OPEX isRunning
[OPEXConsole] Param: value
[OPEXConsole] Ready for parameter [Boolean] >>
false
```
Now, to confirm, ill `peek` it once more.

```
reflect peek com.shinkson47.opex.backend.runtime.environment.OPEX isRunning
[OPEX] [CONSOLE] false
```
Would you look at that. It's now false!

There are many more instructions and uses for the console/
Use `list` and `help` to investigate what's currently available to you, and how to use them.

## Creating your own instructions
OPEX Console contains a CLI utility which uses `javapoet` to allow you to easily create boilerplates for new instructions. Simply execute `console create`, and follow the prompts to fill out the instruction's:
1) name
2) help string (Do not any parameters here!)
3) switches
	1) name
	2) help string (Remember to include your parameters here, following the format described above!)
	3) minimum arguments required (0 if none)
	4) maximum arguments permitted (0 if none)
4) The path to the root of your sources. This may be relative to the working directory i.e `./mygame/src`.
5) The package to export to. i.e `com.me.mygame.instructions`

> _pro tip_ : 
> * The `create` switch accepts an optional parameter `name`. This can be used to skip the first prompt, by providing the name in the arguments, i.e `console create mysystem`
>
> * A switch can accept many


> _nb_ : 
>
> * To create a `DEFAULT` switch, type `DEFAULT` when promted to it's name
> * When all desired switches are added, type `NULL` when prompted for a switch name.
> * When prompting for parameters, OPEX dislays two lines. The first displays the reason for the parameter prompt, and the second indicates rediness, alongside the parameter's type. i.e
```
[OPEXConsole] Param: Name for a new switch. DEFAULT for default switch, NULL to break when all switches are added.
[OPEXConsole] Ready for parameter [String] >>
```

### Loading the export
After refreshing the selected package in your IDE, you should see the instruction in there. 

If you don't it's likely the path was not valid from the working directory, or the package name was not in line with your `src`'s root. Checking your disk to find where the file was exported should indicate what was incorrect.

Once you have the instruction class in your project, restart your game and execute `list` in the console. You should already see your new instruction listed. However, at this stage it won't be too useful until you add some functionality in the code.

### Implementing switch functionality
Open the instruction class, you should find something that looks like this:
```
public final class INSTengine extends Instruction {
  public INSTengine() {
    super("engine", "General engine controls", new haltSwitch());
  }


  private static final class haltSwitch extends Switch {
    public haltSwitch() {
      super("halt", "Registers a halt request [Halt message : String[<=100]?] ", 0, 100);
    }

    @Override
    public boolean doAction(String[] args) {
		// TODO implement halt's functionality.;
		return false;
    }
  }
}
```

This class extends Instruction, and contains sub classes which extend Switch. These switch classes override a `doAction` method, which is where you'll implement the action that a switch performs.

The `args` parameter contains a list of parameters tokens that were parsed to this switch.

> _nb_ : 
> * The min and max arg count will assert the correct number of values exist in this array. The switch will not be activated if the user parses a too many, or not enough parameters for this switch. However, it's currently up to you to sanitize and validate the user's input, as is appropriate.
>
> * To manually add another switch layer, create another switch subclass noting the parameters in the constructor, and ensuring it's added to the instruction by modifying the instruction's super contructor to match `super(name, helpstring, new switch1(), new switch2(), new switch3())`

> _issue_ : Switches may soon be inherited using reflection, removing the need to add them to the constructor manually. ([Issue #17](https://github.com/Pheonix-org/Open-Pheonix-Engine/issues/17))

### Getting input

When scripting switches, it's likely you'll come across a situation where you need to prompt the user for data.

The console has standardised input prompting for the primitive types `boolean`, `int`, and `string`. Other data types, such as `long`, or `short` can be casted from these.

Prompting for data is easy:
```
String name = Console.getParamString("What's the name of this thing?");
int count = Console.getParamInt("How Many?");
boolean accept = Console.getParamBool("Does this thing accept this?");
boolean userIntent = Console.confirm("Are you sure you want to do this?");
```
It even supports dynamically choosing types at runtime:
```
Console.getSpecifiedValue("boolean", "What is the data?");
```
As an example, the above is used in the `reflect` command to poke primitive type fields by dynamically requesting the correct data type for the field being poked.

There's no need to worry about validation, either; The console handles data it for you. It will continually prompt the user to try again if the data they enter is not valid for the type requested, until a valid input is recieved. These calls won't return until the user provides an input which is valid for the data type requested.

> _nb_ : getParamBool is the only exception to this rule. `Boolean.valueOf` will evaluate any value that is not `true` to be `false`. The user can type any invalid input, and it will be interpreted as false.

### Providing feedback

The console has a dedicated method for writing to the console from within an instruction, `Console.instructionWrite`. For ease, there's a wrapper for this call within `Instruction`, so when scripting your switches you can simply use `write` instead. Both give the same result.

```
Console.instructionWrite("Hello!");
write("Hello!");
```
result:
```
[OPEX] [CONSOLE] Hello!
[OPEX] [CONSOLE] Hello!
```

If you wish to write multiple lines within one `write`, the `Console.NL_INDENTED` constant provides a correctly indented new line character. Using this will keep all of your lines withing a string uniformly aligned.

To see this in action, let's take a look at `console`'s help string:

```
"Controls for OPEX's console." +
Console.NL_INDENTED + "Use 'list' and 'help' to get started." +
Console.NL_INDENTED + "To learn more about the console, visit:" +
Console.NL_INDENTED + "https://github.com/Pheonix-org/Open-Pheonix-Engine/wiki/Command-Line-Interface"

```
Which, when rendered in `help`, appears as such:

```
help console
[OPEX] [CONSOLE] ======================= console instruction =======================
				 console : Controls for OPEX's console.
				 Use 'list' and 'help' to get started.
				 To learn more about the console, visit:
				 https://github.com/Pheonix-org/Open-Pheonix-Engine/wiki/Command-Line-Interface
```



### Reporting a successful action
You'll notice that `doAction` also returns a primitive `boolean`. This is indicative of the success or failure of the action. Return true if the action was successful, false otherwise.

It's possible to view the success reported by every switch executed in the console by using `reflect` to poke `com.shinkson47.opex.backend.runtime.console.Console.prefShowSuccess` to `true`, as shown.

```
(Checking the current value)

reflect peek com.shinkson47.opex.backend.runtime.console.Console prefShowSuccess
[OPEX] [CONSOLE] false
[OPEX] [CONSOLE] Console ready for instruction.

(Poking it to true)

reflect poke com.shinkson47.opex.backend.runtime.console.Console prefShowSuccess
[OPEXConsole] Param: value
[OPEXConsole] Ready for parameter [Boolean] >>
true
[OPEX] [CONSOLE] Operation successful : true
[OPEX] [CONSOLE] Console ready for instruction.
```
The console will now print `[OPEX] [CONSOLE] Operation successful : true|false` after every switch execution.

```
list
...
...
[OPEX] [CONSOLE] Operation successful : true
[OPEX] [CONSOLE] Console ready for instruction.
```

## INSTRUCTION_POOL
The `GlobalPools.INSTRUCTION_POOL` contains a loaded instance of every class that extends `Instruction` that OPEX could find at boot. This is the pool and instruction instances that're used all throughout the console. 

Whilst `list` renders the help of each instruction in the pool, we can actually use the `pool` instruction to directly view and modify the keys in the pool (As well as any other pool registered in GlobalPools.AllGlobal):


Viewing the keys:

```
pool keys INSTRUCTION_POOL
[OPEX] [CONSOLE] thread
				 clear
				 reflect
				 console
				 help
				 pool
				 engine
				 list
[OPEX] [CONSOLE] Console ready for instruction.
```

Removing the key `list`:

```
pool remove INSTRUCTION_POOL list
[OPEX] [CONSOLE] Console ready for instruction.
```

Viewing the keys again to see that list is now missing:

```
pool keys INSTRUCTION_POOL
[OPEX] [CONSOLE] thread
				 clear
				 reflect
				 console
				 help
				 pool
				 engine
				 
[OPEX] [CONSOLE] Console ready for instruction.
```

List is no longer a valid command; It's instance does not exist in the `INSTRUCTION_POOL` anymore.
```
list
list is not a valid instruction.
[OPEX] [CONSOLE] Console ready for instruction.
```

## Serializing to disk
For use in CJAR's, such as in a DLC, instruction classes can be serialized from the pool to the disk once they're ready to be built.

Doing this is quite simple, use `console serialize [instruction name: String!, file path : String!]`

For example, 
```
console serialize help ./out
[OPEX] [CONSOLE] Console ready for instruction.
```
Generates

[OUTPUT FILE IMAGE]

> _pro tip_ You test this export by remove the instruction from the pool as shown above, and load it back up from disk using `console deserialize`. It should once again be usable.
> 
> _issue_ : This may be changed to happen automatically to test exports. 
>([Issue #17](https://github.com/Pheonix-org/Open-Pheonix-Engine/issues/17))\