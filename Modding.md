# Modding
We don't know why, but we added mod support. This means you can run extra code every tick, add new shop items, and do anything.

## Setting up the workspace

### Setting Up Workspace (Eclipse)
Create a new project, and call it whatever you want. Next, create a package, and call it whatever you want. If you are using Eclipse to make a mod, you need to edit your build path. Right-click your project folder, click Build Path, then select Configure Build Path. If you are not already in the Libraries Tab, select Libraries, and Click Add External JARs... on the right. Next, you need to locate the directory where you saved our game. If you ever move this jar, you will need to repeat this process. After you have selected your jar and added it, you can now hit Apply and Close at the bottom. 

You are now ready to make your mod.

### Setting Up Workspace (NetBeans)
We don't know.

### Setting Up Workspace (IntelliJ) 
We also don't know.

## Mod making

### The Main Mod Class
To make a mod, create a class extending `Mod` (`com.wearedevs.javaclicker.mod.Mod`). In the constructor of your new class will contain all the code that is run (Registering Handlers and Shop Items).

```java
import com.wearedevs.javaclicker.mod.Mod;

public class MyNewMod extends Mod {
	public MyNewMod() {
		//Code when mod is loaded.
	}
}
```

### Creating Shop Items
To create a shop item, make a new class that extends `ShopItem` (`com.wearedevs.javaclicker.shop.ShopItem`)

```java
import com.wearedevs.javaclicker.shop.ShopItem;

public class MyShopItem extends ShopItem {
	public void onPurchase() {
		//Run Code
	}

	public int getPrice() {
		return 100;
	}

	public String getName() {
		return "My Custom Item";
	}
}
```
Use `getPrice()` and `getName()` to return the price and name of the item. `onPurchase()` is called when the user successfully buys your item.

To add the item to the shop call `ShopHander.unlock(ShopItem item)` with your item. You can make shop item unlock trees by calling `ShopHander.unlock` after purchasing an item.

### Running Extra Game Logic
To add code to the game loop, add a new class that extends `TickHook` (`com.wearedevs.javaclicker.mod.TickHook`). In the `run` method, add the code you want to run per tick. When you want to disable the hook, call `this.disable()`. To add the hook, just create a new instance of it.

```java
import com.wearedevs.javaclicker.mod.TickHook;

public class MyHook extends TickHook {
	public void run() {
		
	}
	
}
```

## Adding Your Mod to the Game
To add your mod or other people's mods to the game, you must put your jar in the mods folder of the game.

To get started, you need to press the Windows Key + R. This will bring up a run dialog. In here, you need to type in `%appdata%`. After that, find a folder named WeAreDevs. After you have found this, you need to open the folder, then open another folder called JavaClicker, then open another called mods. Drag and drop your jar file in here. Your mod should be loaded automatically. 