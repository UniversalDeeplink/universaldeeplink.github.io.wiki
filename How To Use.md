# Preface
ImaginationOverflow Universal Deep Linking plugin enables your games to use **Deep Linking** and **Domain Association** in iOS, Android, Windows 10 (UWP), Standalone (Linux, Mac, and Windows).

**Deep Linking** "*consists of using a uniform resource identifier (URI) that links to a specific location within a mobile app rather than simply launching the app.*" ([Mobile deep linking @ Wikipedia](https://en.wikipedia.org/wiki/Mobile_deep_linking))

**Domain Association** is a similar feature but instead of using custom URIs (*mycustomuri://somecontent*) it utilizes  **Web URIs** (*www.mydomain/somecontent*) to directly open your games on a specific location

Each mobile platform has a specific name for this feature, **iOS** calls it [**Universal Links**](https://developer.apple.com/documentation/uikit/core_app/allowing_apps_and_websites_to_link_to_your_content), **Android** has its [**App links**](https://developer.android.com/training/app-links/) and **Windows 10** named it [**Uri handling**](https://docs.microsoft.com/en-us/windows/uwp/launch-resume/web-to-app-linking), througtout this documentation we will refering the ability to associate a web URI with your game as **Domain Association**.

We will be using our game [Sudoku Zenkai](http://sudokuzenkai.imaginationoverflow.com) ([iOS](https://itunes.apple.com/us/app/sudoku-zenkai/id1350745084), [Android](https://play.google.com/store/apps/details?id=com.imaginationoverflow.sudokuzenkai), [Windows 10](https://www.microsoft.com/store/apps/9ND85HBDBNXZ) and [Steam](http://store.steampowered.com/app/809850)) as a use case throughout this documentation. Anyone that purchases the plugin in entitled to a free Steam key to check a live example of this plugin usage, to get it just contact us on our [Discord channel](https://discord.gg/WNQqeTW) or via [mail](mailto://contact@imaginationoverflow.com)

Universal Deep Linking plugin enables your games to use **Deep Linking** on iOS, Android, Windows (UWP), Windows, Mac, Linux and Steam (Linux, Mac, and Windows). 

Currently, the plugin supports **Domain Association** to iOS, Android and Windows UWP (Mobile, Tablet, and Desktop).


# Using the Plugin
The plugin uses a single event where you need to register in order to receive Deep Linking or Domain Association activations:


```
#!c#
void Start()
{
	ImaginationOverflow.UniversalDeepLinking.DeepLinkManager.Instance.LinkActivated += Instance_LinkActivated;
}

private void Instance_LinkActivated(ImaginationOverflow.UniversalDeepLinking.LinkActivation s)
{
	//
	//  my activation code
	//
}

```
Never forget to remove your event registration when the **GameObject** where you registered it is **destroyed**:


```
#!c#
void OnDestroy()
{
	ImaginationOverflow.UniversalDeepLinking.DeepLinkManager.Instance.LinkActivated -= Instance_LinkActivated;
}
```

The **LinkActivated** event will be triggered when your game is **started** or **resumed** by a Deep Link or Domain activation.

The **LinkActivated** event single argument **LinkActivation** contains the Uri that triggered the game activation, a string with the raw [Query String](https://en.wikipedia.org/wiki/Query_string) and a Dictionary with the query string already processed: 

```
#!c#

public class LinkActivation
{
	public string Uri { get; private set; }

	public string RawQueryString { get; private set; }

	public Dictionary<string, string> QueryString { get; private set; }
}
```

Consider the following example:

```
#!c#
private void Instance_LinkActivated2(ImaginationOverflow.UniversalDeepLinking.LinkActivation linkActivation)
{
	var url = linkActivation.Url;
	var querystring = linkActivation.RawQueryString;
	var qParameter = linkActivation.QueryString["q"];
}

```
If Sudoku Zenkai is activated with the following link:

https://sudokuzenkai.imaginationoverflow.com/dailychallenge?q=ZMORw4TDhcOKw4fDisOKw4jDhMOFw4bDjMOEw4TDhMOEw4TDhMOEw4TClA==

The variables values would be:

* **url** - https://sudokuzenkai.imaginationoverflow.com/dailychallenge?q=ZMORw4TDhcOKw4fDisOKw4jDhMOFw4bDjMOEw4TDhMOEw4TDhMOEw4TClA==
* **querystring** - q=ZMORw4TDhcOKw4fDisOKw4jDhMOFw4bDjMOEw4TDhMOEw4TDhMOEw4TClA==
* **qParameter** - ZMORw4TDhcOKw4fDisOKw4jDhMOFw4bDjMOEw4TDhMOEw4TDhMOEw4TClA==

If you have the game installed on your device right now, instead of using the site URI you can use the deep linking URI instead:

sudokuzenkai://dailychallenge?q=ZMORw4TDhcOKw4fDisOKw4jDhMOFw4bDjMOEw4TDhMOEw4TDhMOEw4TClA==

You should be seeing the exact puzzle as seen below.

![szbb.png](https://bitbucket.org/repo/gkGpkr4/images/130400414-szbb.png)

# Configuring the Plugin

The configuration interface is under **Window** -> **ImaginationOverflow** -> **Universal DeepLink Configuration**

![configuration.png](https://bitbucket.org/repo/gkGpkr4/images/3344962158-configuration.png)

![configuration.png](https://bitbucket.org/repo/gkGpkr4/images/4123973642-configuration.png)

On some platforms, the operating system ask the player what app she wishes to use after clicking a custom URI, the **Display Name** allows you to configure what name will the OS show on that occasion.
The **Steam App Id** is for Steam only games, you can read about Steam integration is [INSERT STEAM DOCUMENTATION HERE]. 
The plugin allows you to configure the deep linking and domain association globally or per platform.

## Global Configuration ##
![configuration.png](https://bitbucket.org/repo/gkGpkr4/images/2376466814-configuration.png)

If you are using the same custom URIs and Domains for every platform, you only need to setup it once and the plugin will automatically propagate all data to all platforms as you build for them.

To configure a Deep Link or a Domain Association you need to provide:

* **Scheme** - it can be anything you wish, remember to check the Stores for other apps or games that are also using an URI you wish to adopt (when configuring for deep linking), for domain association it's usually **http**, if your site supports **https** add another entry to the list.
* **Host** - this parameter is usually only used for domain association, here you should put the host of your website
* **Path** - some platforms support which **paths** the application should be activated, but usually this is accomplished using other configuration files see [DOMAIN ASSOCIATION CONFIG FILES].

## Per Platform Configuration ##
When you wish to override any configuration for a specific platform you can do that by clicking on the specific platform checkbox. After that, you just need to fill out the Deep Linking and Domain Association data or leave it empty if you do not wish to support these features for that specific platform. Note that by checking a platform none of the global configurations will be used for that specific platform.

![configuration.png](https://bitbucket.org/repo/gkGpkr4/images/354124551-configuration.png)

In the example above, we've changed the **Android** Deep Linking **scheme** to **sudokuzenkaidroid** and disabled the Domain Association capability. The remaining platforms will continue to use the global configurations.

# Testing #
After your game is deployed to a device, you can test the integration simply by clicking on a configured URI on any app or website. As an example, you can send yourself a message (on any messaging app) or an email with the proper URI.

## Editor ##
![configuration.png](https://bitbucket.org/repo/gkGpkr4/images/2376466814-configuration.png)

We include a simple interface where you can test your deep linking activation without deploying, you can insert any valid and invalid URIs in order to test your integration. 

![configuration.png](https://bitbucket.org/repo/gkGpkr4/images/1238534982-configuration.png)

When you press Debug, the LinkActivated will be triggered and your callback called if the application is running in the editor.

## iOS ##
### Simulator ###
After your game is installed on a simulator, open a terminal and run the following command:


```
#!bash

xcrun simctl openurl booted "[MY_URI_HERE]"
```
#### Examples ####

```
#!bash

xcrun simctl openurl booted "sudokuzenkai://dailychallenge?q=ZMORw4TDhcOKw4fDisOKw4jDhMOFw4bDjMOEw4TDhMOEw4TDhMOEw4TClA=="
```

```
#!bash

xcrun simctl openurl booted "https://sudokuzenkai.imaginationoverflow.com/dailychallenge?q=ZMORw4TDhcOKw4fDisOKw4jDhMOFw4bDjMOEw4TDhMOEw4TDhMOEw4TClA=="
```



## Android ##
Open a terminal on your development machine, open a terminal (console or powershell) and run the command:

```
#!bash

adb shell am start -W -a android.intent.action.VIEW -d "[MY_URI_HERE]"
```

#### Examples ####

```
#!bash

adb shell am start -W -a android.intent.action.VIEW -d "sudokuzenkai://dailychallenge?q=ZMORw4TDhcOKw4fDisOKw4jDhMOFw4bDjMOEw4TDhMOEw4TDhMOEw4TClA=="
```

```
#!bash

adb shell am start -W -a android.intent.action.VIEW -d "https://sudokuzenkai.imaginationoverflow.com/dailychallenge?q=ZMORw4TDhcOKw4fDisOKw4jDhMOFw4bDjMOEw4TDhMOEw4TDhMOEw4TClA=="
```





## Windows 10 ##
You can use windows run program to test your integration, just click on the **Windows Button** and **R** and place your URI on the command option and press **Ok**. 
![configuration.png](https://bitbucket.org/repo/gkGpkr4/images/1928454388-configuration.png)

## Mac ##
Open up a terminal and use the **Open** command:
```
#!bash

open  [MY_URI_HERE]
```

```
#!bash

open  sudokuzenkai://dailychallenge?q=ZMORw4TDhcOKw4fDisOKw4jDhMOFw4bDjMOEw4TDhMOEw4TDhMOEw4TClA==
```

## Linux ##
On Linux you can use the xdg-open command to test your integration, open up a terminal and run the following command.

```
#!bash

xdg-open  [MY_URI_HERE]
```

```
#!bash

xdg-open  sudokuzenkai://dailychallenge?q=ZMORw4TDhcOKw4fDisOKw4jDhMOFw4bDjMOEw4TDhMOEw4TDhMOEw4TClA==
```

# Standalone Considerations #

On Windows and Linux standalone builds, the Deep Linking is only configured when the game runs the first time, so even if the player has the game installed on his machine, if he didn't play at least one time, the Deep Linking connection won't activate the game.
For further details on why this happens, you can check our Deep Dive section [INSERT LINK HERE]