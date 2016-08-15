# Translating Kingdom Keys

If you'd like to help translate Kingdom Keys into another language this guide will show you how you can do so.

First of all you'll need an Github account.

Then you'll need to fork the repository, shown below.
![Fork button](http://i.imgur.com/RJ9wiCF.png)

Once you've done that go to your forked version of the repository and navigate to /src/main/resources/assets/kk/lang/
![Lang folder](http://i.imgur.com/ZjZEEXS.png)

If the language file already exists you can edit the file if you want to improve it but please do not change the en_US file or the en_GB file

Click 'Create new file' and name it "xx_XX.lang" where "xx_XX" is the locale code [which you can find here](http://minecraft.gamepedia.com/Language)
So if you wanted to translate the mod into French you would name the file "fr_FR.lang"

Now to translate the mod, copy everything from "en_US.lang"
It should look something like this
![Language file](http://i.imgur.com/tK8ETEY.png)

Now this is where you can translate everything

So for example if you wanted to translate the achievement for getting keyblade armour into british english you would do this
en_US: achievement.getkeybladearmor.desc=Wear a Keyblade Armor
en_GB: achievement.getkeybladearmor.desc=Wear a Keyblade Armour

Once you've completed the file go down to the bottom of the page and click the green button that says "Commit new file"

Now you just need to create a pull request
![Create pull request](http://i.imgur.com/rhZJEGd.png)

Then just click the green button which says "Create pull request"

Once you've done this we'll just need to accept the pull request and merge it.