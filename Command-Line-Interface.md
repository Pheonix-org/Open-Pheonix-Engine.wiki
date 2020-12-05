# Command Line Interface

The CLI is a useful and powerful tool for polling status or modifying values at runtime. Learning the basics of how it works now will be greatly beneficial to you as you develop.

To begin, let's boot OPEX back up. Run your client class, or if you haven't created one yet run `backend.runtime.environment.OPEXPresentation`.

Studying the console, we can see the engine go through it's startup routine. You'll notice that one of the first threads to start is the console, which prompts you to use `help` and `list` to get started.

> _nb_ : The console is most readable when displayed in a wide view port.
> 
> This prevents line wrap-around.

Some of the most useful instructions know are:   

### `list`
Lists all of the commands that're currently available.

```
list
[OPEX] [CONSOLE] thread : Controls OPEX's thread manager
[OPEX] [CONSOLE] clear : Writes 100 blank lines to the console
...
```

> _nb_ : Using the `verbose` switch produces fully rendered help strings for all instructions, and all switches. i.e :
> ```


```

### `Help` 
Displays the help string for other instructions.

Invoked simularly to the unix `man`, `help [instruction name]` will dump the rendered help string for an instruction and all of it's switches.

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