# Example / Walkthrough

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
- A `PlayerInventory` `playerInventory`, essential even if you don't directly use it.

Those arguments should usually be passed through a constructor, so let's make one:

```java
public BackpackContainer(int synchronizationID, PlayerInventory playerInventory)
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

```java
WInterface mainInterface = getInterface();
```

Notice, however, that it does not, by default, have a background panel (those gray things)!
We must add one ourselves - since this appears to the player, it needs a `Size` and a `Position`!

```java
WPanel mainPanel = mainInterface.createChild(WPanel::new, Position.of(0, 0, 0), Size.of(9 * 18 + 8, 3 * 18 + 108)).setParent(mainInterface);
```

You can see a few distinctive things there. Firstly, we create a `WPanel` instance. Then, assign it a `Position` of `(0, 0, 0)` - in order, X, Y, and Z.

Wait, Z?

Well, Z means depth. The lower the Z, the further from the camera.

Afterwards, we assign it a `Size` of width `9 * 18 + 8` and height `3 * 18 + 108`. Why `9` and `3`?

Because that's the width and height of our slot array, and we want to cover that!

Now, about that `+ 8`, and that `+ 108`?

Those are offsets to allow a bit of space before and after the widgets, so they aren't directly touching the borders of the panel.

We must then give it a bit of data:

```java
mainPanel.setLabel(container.name);

mainPanel.setOnAlign(WAbstractWidget::center);

mainPanel.center();

mainInterface.add(mainPanel);
```

Okay, that's enough panel for me. Let's add the `WSlot`s!

```java
WSlot.addPlayerInventory(Position.of(mainPanel, ((mainPanel.getWidth()) / 2) - (int) (18 * 4.5f), 3 * 18 + 24, 1), Size.of(18, 18), mainInterface);
WSlot.addArray(Position.of(mainPanel, 4, 19, 1), Size.of(18, 18), mainInterface, 0, BackpackContainer.BACKPACK_INVENTORY, 9, 3);
```

```java
I'll leave that for you to figure out - don't bother too much with the positions, offsets and widths - all you need to know is that when Position::of is given a widget as a parameter, the position is relative to that widget's position. Unlike the Container's arrays, however, you may realize these have Sizes and Positions, meaning they're actually drawn - in other words, they're client-side widgets.
```

## Registering the Container and the Screen

You now have a fully function Container, and a fully functional Screen - congratulations!

But wait, you can't even open them! None of this was worth it!

_Just kidding._

Firstly, you need an `Identifier` for your container. This is usually a `public static final` field in the class where you register your containers. Let's go with:

```java
public static final Identifier BACKPACK_CONTAINER = new Identifier("example", "backpack_container");
```

Somewhere, register your Container with Fabric API, on both client-side _and_ server-side:

```java
ContainerProviderRegistry.INSTANCE.registerFactory(BACKPACK_CONTAINER,
      (syncId, id, player, buf) -> new BackpackContainer(syncId, buf.readText(), player.inventory));
```

Then, register the Screen:

```java
ScreenProviderRegistry.INSTANCE.registerFactory(ContainerRegistry.BACKPACK_CONTAINER, BackpackContainerScreen::new);
```

And now... open it somewhere! For example, let's open it on an Item's `use`:

```java
@Override
public TypedActionResult<ItemStack> use(World world, PlayerEntity user, Hand hand) {
   if (!world.isClient) {
      ContainerProviderRegistry.INSTANCE.openContainer(ContainerRegistry.BACKPACK_CONTAINER, user, (buffer) -> {
         buffer.writeText(new TranslatableText(this.getTranslationKey()));
      });
   }
   return TypedActionResult.success(user.getMainHandStack());
}
```

As you may see, you should never open it on the client-side. Always open the Container on the server-side, and vanilla will take care of sending that to the client. With that out of the way, you should now see your beautiful backpack's Container!

## Implementing Backpack Behavior

You have a backpack Container, and a backpack Screen - but what is that worth?

For fun, let's make it actually work - conveniently, Spinnery makes that very easy.

Firstly, a backpack stores its items in its NBT data, internally referred to as a `CompoundTag`. As such, whenever you open the container, you need to read the inventory from the `ItemStack` the player used onto the inventory you just created. But wait, how do I get that stack?

Firstly, add a new `ItemStack` class member:

```java
ItemStack backpackStack;
```

Afterwards, on the constructor, update its value:

```java
backpackStack = player.getStackInHand(player.getActiveHand());
```

It's fairly simple. Then, make use of `InventoryUtilities` to de-serialize the inventory from the tag onto the inventory:

```java
backpackInventory = InventoryUtilities.read(backpackStack.getTag());
```

If you tried to run that, you'd realize it'd error, because the tag of the stack may be empty if the backpack was just crafted. You can solve that by only loading the inventory when the `backpackStack.hasTag()`, thus wrapping the above code in an `if` with such condition.

You now have a properly de-serialized inventory Spinnery can interact with. Now, add an `InventoryListener` that will update the backpack's NBT data whenever a `WSlot` is manipulated:

```java
backpackInventory.addListener(new InventoryListener() {
   @Override
   public void onInvChange(Inventory inventory) {
      backpackStack.setTag(InventoryUtilities.write(getInventory(BACKPACK_INVENTORY), new CompoundTag()));
   }
});
```

You can replace it with a lambda if so desired. Great, you've got that done... but what happens when you close the Container? You should also save the NBT data there for safety.

```java
@Override
public void close(PlayerEntity player) {
   backpackStack.setTag(InventoryUtilities.write(getInventory(BACKPACK_INVENTORY), new CompoundTag()));

   super.close(player);
}
```

Great, you now have a fully working backpack. That was quite simple, wasn't it?

You now know the basics of how Spinnery works, meaning I'll be throwing some code at you in the next pages and you should be able to figure that out by yourself!