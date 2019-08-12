## Table of Contents
* [Introduction](#intro)  
* [Obtaining your Copy](#obtain)  
* [Installation](#install)
* [Getting Started](#getstarted)
  - [Getting your Founder Rank](#getstarted-founder)
  - [Accessing the Menu](#getstarted-menu)
  - [Using the Menu](#getstarted-using)
* [Using Commands](#commands)
  - [Graphical Interface](#commands-interface)
  - [Chat Commands](#commands-chat)
  - [Silent Commands](#commands-silent)

## Introduction
So you've heard about some administration modification for Garry's Mod from a friend and you decided to purchase it and try it yourself. You've been through the checkout process and have successfully purchased ServerGuard - but what now?

Obviously you want to get ServerGuard up and running as soon as possible without any kind of hassle. Since you're migrating to a completely new administration modification that you may not have been using before, you'll have to learn how to utilize it as well. If the sound of having to learn things all over again sounds daunting or annoying - don't fret! We've made sure that ServerGuard is as simple and easy-to-use as can be, without sacrificing the fact that it's powerful at the same time. This guide will cover a variety of subjects regarding ServerGuard. From installation to configuration, and to useful tips.

If you're a power user of sorts, then you might have to skip some pieces of the guide to get to the useful content you'd need. You can skip to sections by clicking the links in the table of contents in the page above.

## Obtaining your Copy
Once you've registered an account on the ServerGuard website and have successfully completed the checkout process, you can now download your copy of ServerGuard.  To do this,  make sure you have logged in with the details that you've used to register (quite obviously), and click the Downloads navigation button located in the top right area of the website. In that area of the website, you will see the current release version of ServerGuard and a link to download it. Simply click on the link and you will be forwarded to a page where your download will start automatically.

Since we do update ServerGuard from time to time, you're going to have to visit the website to grab the latest version for use on your servers. We highly recommend that you update as soon as possible because the latest versions may include new features, enhancements, critical bug fixes, etc. When you visit the downloads section and you haven't updated to the latest version of ServerGuard, the website will display a notice for you prompting you to update to the latest version.

![The ServerGuard downloads page.](http://gmodserverguard.com/assets/images/userguide/downloads.png)  
_The ServerGuard downloads page._

## Installation
You've finally gone and downloaded the archive containing the ServerGuard addon, and you're ready to roll with your fancy new administration modification. But now the only obstacle that stands in your way is actually getting it onto your server. You're presented with a ZIP file and no indication of what to do with it. Don't you worry ol' bean, installation is as simple as downloading it in the first place!

At this point, we're either assuming that you either have a rented Garry's Mod server, or you're hosting one yourself either on a dedicated box in Miami or on your old Pentium 4 computer in your mother's basement. Whatever the case may be, you need access to the garrysmod/addons folder in your game server's root directory.

Now let's get started. Once you have your copy downloaded, place it somewhere that you can refer back to easily. Our location of choice is the desktop, but C:\Windows\system32 works as well if you really want to make it hard for yourself (don't do this). We recommend [7-zip](http://www.7-zip.org/) as the software of choice for opening up archives and such (it's free!). When you open up the ZIP archive that you've downloaded, you should see a folder called serverguard. Depending on what archiving software you're using, you should be able to simply drag the folder onto your desktop to extract it. If you open the archive and you see folders like lua or materials, make a new folder on your desktop called serverguard and drag those folders into the folder you've just created (sometimes we forget to package the addon the same way - we're only human!).

With that serverguard folder sitting nice and tidy on your desktop - or wherever you've extracted it - you should be ready to throw it onto your server to get it up and running. Navigate to your server's addons directory (which should be somewhere like C:\Server\garrysmod\addons) and simply drop the serverguard folder into the addons folder. Give your server a full restart if you haven't already and you should be good to go!

![Your addons folder.](http://gmodserverguard.com/assets/images/userguide/addons.png)<br />
_What your server's addons folder should look similar to after installation._

## MySQL
Server guard currently supports both mysqloo and tmysql4, however tmysql4 is depricated and so mysqloo should be used instead unless you cannot use it, then you can use tmysql4. To enable MySQL on your server you will first need to enter your database details, this can be done by following the steps below.

1. Copy the file called "mysql.example.cfg" from the serverguard addon folder in to your garrysmod/addons, then rename it to "serverguard_mysql.cfg"
2. Change the 0 after "enabled" to a 1
3. Change the example_user, example_pass, example_db and example.com to your database's username, password, database name and host
4. Change example_socket to the port used on your database
5. Finally change "sqlite" to the module you are using, either "tmysql4" (not recommended) or "mysqloo"

After this you need to change one more value:
1. Go to addons/serverguard/lua/modules/sv_mysql.lua
2. Change the "sqlite" in `Module = "sqlite"` on line 16 to either "mysqloo" or "tmysql4" depending on your module.

## Getting Started
Now that you've installed ServerGuard onto your server, you're wanting to dive right into banning people, right? Except... Wait a second, I have no idea how to open the menu or even ban people! Hold on, I'm not even the owner of the server - how do I fix this? Now, now. Hold your horses, we're going to set everything up for you to get to the banning ASAP.

## Getting your Founder Rank
We're assuming that you're the one that's getting the Founder rank - the rank that holds the highest power out of all the ranks. Since nobody on the server has the Founder rank that can give the the rank in the first place, you're going to have to do it from the server's console or use rcon. We're not going to get in depth on how to access your server's console; if you're hosting the server yourself, you should be able to see the console anyway. Otherwise, go on a quick Google session and look up source rcon and HLSW. You'll be able to run server console commands from your own computer.

When you've joined the server and are ready to receive your rank, type in the command `serverguard_setowner <name>`. This will find a player with the name that you've specified (in this case, specify your name), and give them the Founder rank. If everything goes well, you'll see a prompt in chat saying that your rank has been set to Founder.

![Setting a founder rank.](http://gmodserverguard.com/assets/images/userguide/founder.png)<br />
_Setting a player's rank to Founder._

## Accessing the Menu
Oh boy, look at that shiny new Founder rank you're wearing. Lookin' good! I bet you're thinking, "Now it's time to get my ban on!" Not quite, but you're almost there my fine friend. You need to open up the menu and find out where the heck the ban button is! How do you open the menu, you ask? Well, there are two ways. You can use the chat, or you can bind a key for quicker access. To open the menu using the chat, simply type `!menu` and the ServerGuard menu should pop up in the center of your screen. If you'd like to have a key to open the menu, open up your console by pressing ~, and type `bind b +serverguard_menu` into the text box and smack your enter key. Not too hard though, you could potentially break your keyboard. You are now able to press and hold B on your keyboard to bring up the menu. If you don't like having to hold B and you'd rather have a different key, just replace the `b` in the command shown above with a key of your choice. There is also a quickmenu for rapid management that you can bind a key to. For example, `bind n +serverguard_quickmenu` will allow you to hold n for the quickmenu.

![Opening the menu.](http://gmodserverguard.com/assets/images/userguide/first-menu.png)<br /> 
_Opening the ServerGuard menu for the first time._

## Using the Menu
The menu is fairly simple to get around, everything is separated into categories on the left-hand side of the menu, and the content for each category is shown on the right. Pressing the x in the top-right hand corner will close the menu. However if you've bound a key to opening the menu, letting go of the key you've bound it to will also close the menu.

You can scroll through the various categories by using the scroll bar, or your mouse's scroll wheel if it has one. Clicking on an icon will bring up that category's contents. Some categories may not have their content displayed as soon as you open up the category, you may need to manually refresh it. This is due to the fact that there may be too much data to have stored at once, so ServerGuard sends over any data that it needs when it's needed, such as the ban list, news articles, etc.

When you hover your mouse over some things like an entry in a list, you may have a tooltip show up that will tell you some quick information that may be useful to what you're trying to achieve. Right clicking certain things may also bring up a menu where you can interact with the item you've selected.

## Using Commands
In ServerGuard, there are two different ways of using commands to administrate your server. The first way is through the graphical interface by opening the menu, viewing the player list tab, and doing the respective actions there. You can also use the chat to administrate your server as well. Using the chat can be quicker than navigating through the menus, but it all comes down to your personal preference on which way you want to execute commands. If you don't know what kind of commands you can execute, you can consult the in-game list by clicking on the `Command list` category in the menu.

## Graphical Interface
If you like looking at an eye-pleasing interface to do your administration, then we've got you covered. Hit the bound key for opening the menu that was mentioned earlier, and scroll through the categories on the left-hand side of the window until you see a category that is labelled `Manage players`. This category lists all the players that are currently connected to the server, and some information about them - such as their name, rank, Steam ID, etc. If you click on the row that contains the player you wish to administrate, a list of options should pop up. These options are the various things that you can do to the player. Clicking on the option will run the command and you'll be able to see the feedback in the chat.

![Using the menu for administrating a player.](http://gmodserverguard.com/assets/images/userguide/user-interface.png)<br />
_Using the graphical interface for administrating a player._

## Chat Commands
If you're all about the old style of administration, then you're in luck! All of the commands available in ServerGuard are able to be ran via the graphical interface, or using the standard chat commands! To do this, simply type the name of the command prefixed with an exclamation mark. So if you wanted to open the menu, you would open up the chat and type in `!menu`. Commands that accept arguments can also be used in the chat. For example, the `kick` command. If you wanted to ban a person with the name Rain with the reason "Spamming grave stones, ruining roleplay", you would simply type in the command, the name of the player, the length of the ban in minutes, and then the reason: `!ban rain Spamming grave stones, ruining roleplay`.

Notice that we didn't even type the name of the player exactly? ServerGuard tries to match a players with the most similar name to the one you typed. If there is a duplication, i.e: you specifying the name "bot" and there are two players on the server with the names "Bot01" and "Bot02", ServerGuard will run the command on all of the players that fit that search criteria. Some commands don't allow you to run them on more than one person. In that case, ServerGuard will notify you that there was more than one player found with that name. When this happens, try making your search term more specific. Like typing "bot01" instead of just "bot" as the name or even pasting in the user's Steam ID/IP Address/Community ID/etc. When the command successfully executes on the player(s) that you specified, there will be a message in the chat that is visible to everyone saying that you've done so and so to that player.

You can also use special identifiers to describe a group of people to run your command on. Specifying `^` as the name of your target will specify only yourself. It's just a shorthand way of writing your own name in the command. So you'd go ahead and type `!hp ^ 100` to set your health to 100. As well, you can use `*` to specify everyone, or use the `#` symbol and then the unique ID of a rank - like "administrator" to specify everyone that has the "administrator" rank (i.e `!hp #administrator 100`). You can also use `!` to negate any one special identifier. `!^` would be everyone but yourself and `!#administrator` would be everyone that doesn't have the administrator rank. You can use `!*` to specify nobody but that would be pretty redundant!

![Using the chat for adminisrating a player.](http://gmodserverguard.com/assets/images/userguide/chat-feedback.png)<br />
_The feedback message saying that someone has kicked a player._

## Silent Commands
Sometimes you need to execute a command without having the feedback message show up in the chat for everyone to see. We're not going to ask why, but it's there if you need to. Please note that you are unable to execute a command silently through the graphical interface; you have to use the chat. To execute a command silently, change the prefix that you insert for commands to an at symbol (`~`). For example, if you want to slap that pesky bot silently, you would type in `~slap bot`, instead of typing `!slap bot`. It's important to also note that your commands will still show up in the console and/or the logs. Silent commands aren't made to completely hide the fact you ran a command, only removing the feedback message in the chat.