# Getting started

## Importing the library
To start using OPEX, you first need to get a copy loaded into your project.


1) Download the latest library JAR from the [Releases](https://github.com/Pheonix-org/Open-Pheonix-Engine/releases) page.
2) Move the project to your project's library folder.
3) Add the library to your Java, Kotlin or Scala project.
	* In IntelliJ, 
		* 1) Open `File > Project Structure...`.
		* 2) Navigate to the Liraries tab
		* 3) `+ > Java`
		* 4) Select the OPEX Library from your file system.
		* 5) Navigate to the Modules tab, select your project module, and open the `Dependencies` tab.
		* 6) Select `+ > Library` then choose the newly added OPEX Library.
		* 7) In the `Dependencies` list, Under the `Export` column, select OPEX. This will export the library when your project, so your game and OPEX are shipped in the same JAR.
	* In Eclipse,  
		* 1) In the `Package Explorer`, right click your project's root
		* 2) Select `Build Path > Add External Library`
		* 3) Locate the Jar.

OPEX should now be available in your project, and you're ready to start using it.


## Creating your First Client
Now you have OPEX available in your project, it's time to create your client class.
The client class is the crutial entry point for using the engine, and booting your game. OPEX Will not boot without one.

An OPEXGame client is simply a class that extends OPEXGame; Any class that extends OPEXGame is valid as a bootable game.

> _nb_ :
>
> OPEX will only boot once per runtime. Once booted with a valid client, the client is *locked*. It may not be changed, and the engine cannot be started again. If the engine refuses a startup call, an `OPEXStartFailure` exception is thrown.
>
> At any time post boot, the booted game client instance can be found statically at ``OPEX.getGameSuper()``

> _nb_ : the following is likely to change in the near future ([Issue #12](https://github.com/Pheonix-org/Open-Pheonix-Engine/issues/12))

```java
public class myGame extends OPEXGame {

	@Override
    public Version version() {
        return new Version(2020,7,5,"A");
    }

	public static main(String[] args) {
		// The main method that JVM will boot to.
	}

	public myGame(){
		// Instantiator : Use to invoke pre-boot routines.
	}

    @Override
    public void run() {
		// Invoke post-boot routines
    }

	@Override
    public void stop() {
		// Invoke shutdown routines
    }
}
```

Notice that `OPEXGame` provides the class with three notification interfaces:
* version
	* Provides the client's OPEX standard build version.
	Used in calculating compatability.
* run
	* Once the engine has booted, this method is used to run your game startup.
* stop
	* Notifies the client that the engine is shutting down, and the client should perform any shutdown invocations to clean up, and shutdown gracefully.

## Launching the Client via OPEX
Now, to launch our class we can simply modify the `main`, with the following requirements in mind:

* `new OPEX()` can throw an `OPEXStartFailure` exception.
* We need an instance of our `myGame` class to hand off to the startup call which will be treated as the main client.

```java
	public static main(String[] args) throws OPEXStartFailure {
		new OPEX(			// Invoke the engine 
			new myGame()	// with a new instance of the game client.
		); 
	}
```

Running this main gets us a valid engine startup, resulting in the splash screen displaying for a few seconds, before closing to make way for our game, and it gets booted!

At this point it may look like nothing much is happening since our class is empty, however a quick look at the console in our IDE will show us that the engine is indeed running and ready. For now, we can close it untill we've added someting exciting to our client.

> _nb_ : Within the console, the `engine halt` instruction will register a request to gracefully shutdown both the engine, and the client - as opposed to forcefully stopping via an IDE.