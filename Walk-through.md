# Walk-through

Spinnery is a GUI library for Minecraft 1.15 to 1.16. Written to be severely abstracted to allow for quick porting and less dependency on Minecraft code, it is by all means a fairly capable framework, not directly based on existing models. Effectively, it can be subdivided as seen in the following graph:

![](https://gblobscdn.gitbook.com/assets%2F-LzJ6OfmI56yvOuYV-vX%2F-M0iqk4_Rf1-RQjXGMvj%2F-M0isYEmA3zHfFuHoOUq%2FSpinnery%20Backend.png?alt=media&token=da1d75de-01dd-4499-94b8-57a7cf494b9f)

While complicated at first, the architecture, to the end user, is simple. Given examples are worth a thousand words, let's get right onto that:

## Adding a ContainerScreen

Firstly, what _is_ a ContainerScreen?
A ContainerScreen is Minecraft's way of specifying that a given Screen (GUI) has to be handled server-side. Mostly used when slots are necessary, it will likely be your main variety of screen - meaning you should probably learn how it works on a basic level.

![](https://gblobscdn.gitbook.com/assets%2F-LzJ6OfmI56yvOuYV-vX%2F-M0iqk4_Rf1-RQjXGMvj%2F-M0itnkN-tzvTHWMcF3H%2FUntitled%20Diagram.png?alt=media&token=1ac11b14-3b2a-496d-96b6-1ba91fd9b641)

As you can see, it is compromised of two elements: a Screen, and a Container. Due to certain constraints, you won't touch the default Container class. Instead, you will base yourself on the `BaseContainer` class provided by Spinnery itself.

Moving on, a `BaseContainer` is responsible for holding widgets that need server-side handling - `WSlot` and any class that implements `WNetworked`, for example. Let's write a small GUI for a backpack, shall we?

Firstly, we must start by writing a class that extends `BaseContainer`:

```java
public class BackpackContainer extends BaseContainer
```

We must then create a default constructor for it - but first, a backpack has an inventory, right?
You must then create an `int` identifier for it, so Spinnery can properly handle things in the back-end.

```java
public static final int BACKPACK_INVENTORY = 1;
```

With that out of the way, let's move onto the juicy details!
Firstly, what does a backpack's Container (and Screen) need?

- An `int` `synchronizationId`, so we can match Containers on the back-end.
- A `Text` `name`, so the Container itself has a name.
- A `PlayerInventory` `playerInventory`, essential even if you don't directly use it.

Those arguments should usually be passed through a constructor, so let's make one:

```java
public BackpackContainer(int synchronizationID, Text name, PlayerInventory playerInventory)
```

With that done, we now need to call `super` to set up the `BaseContainer` itself:

```java
super(name, synchronizationID, playerInventory);
```

And now, we get to a small roadblock - you need to pick a way to build the Screen (its constructor receives a Container). It's usually done by storing variables in the Container and accessing them in the Screen, so we'll have to save some data to the Container already! (`name` and `player`)
To do so, add those two variables to the class:

```java
public Text name;
public PlayerEntity player;
```

And then, right after the `super` call, set their values:

```java
this.name = name;
this.player = playerInventory.player;
```

With that out of the way, we'll now deal with Spinnery itself. You see, a Container contains a `WInterface`, responsible for handling all widgets you want to add to the Container (remember, only server-side ones here). Let's quickly acquire it:

```java
WInterface mainInterface = getInterface();
```

Great! We can start adding widgets - as soon as we make an inventory for the backpack, and add it to the interface. Spinnery provides you with `BaseInventory` to handle slots with stack size limits higher than default. Let's go with something simple here - a backpack with 27 slots, thus an inventory with 27 stacks.

```java
BaseInventory backpackInventory = new BaseInventory(27);
```

Remember the identifier you created for it? Time to put it to use!

```java
getInventories().put(BACKPACK_INVENTORY, backpackInventory);
```

And now, we need to add the slots themselves!
That's done with a few methods:

- Individually, with (works for any class that can hold widgets!):
```java
mainInterface.createChild(WSlot::new);
```

- As an array (due to being server-side, they do not need Size nor Position), where we'll replace:

  - `SLOT_NUMBER` with `0`;

  - `INVENTORY_NUMBER` with `BACKPACK_INVENTORY`;

  - `ARRAY_WIDTH` with `9`;

  - `ARRAY_HEIGHT` with `3`;

  - Note: `SLOT_NUMBER` is used to specify the inventory slot from which the array starts.

```java
WSlot.addHeadlessArray(mainInterface, SLOT_NUMBER, INVENTORY_NUMBER, ARRAY_WIDTH, ARRAY_HEIGHT);
```

- As a player inventory array, with:

```java
WSlot.addHeadlessPlayerInventory(mainInterface);
```

You see, that's three ways of adding them! We'll be settling on adding one headless array, and one headless player inventory array for now:

```java
WSlot.addHeadlessArray(mainInterface, 0, BACKPACK_INVENTORY, 9, 3);
WSlot.addHeadlessPlayerInventory(mainInterface);
```

With that done, congratulations: you now have a working Container! - but wait, you still need a screen.

## Adding a Screen

A Screen is a class that `extends` `BaseScreen`. It is responsible for holding client-side widgets - so, they have Sizes and Positions. A Screen starts similarly to a Container:

```java
public class BackpackContainerScreen extends BaseContainerScreen<BackpackContainer> {
   public BackpackContainerScreen(BackpackContainer container) {
      super(container.name, container, container.player);
   }
}
```

Remember when we stored variables in the Container? We use them here to give the Screen's `super` a name, a `Container`, and a `PlayerEntity`.

We'll once again be acquiring the `WInterface`:

// TODO-REST

FOR NOW, USE THE GITBOOK: https://vini2003.gitbook.io/spinnery/