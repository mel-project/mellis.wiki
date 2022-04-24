
# How to install `Mellis`

In this tutorial we will demostrate how to create your first Themelio Wallet using `Mellis` and we will also give you a couple options for recieving your first  `MEL`. Depending on your platform, installing `Mellis` can be more or less involved, keep in mind that installation is the hardest step. If you have any questions please reach out to us on our [Discord](https://Discord.gg/mc2AspzG), not only will that help us help you, but it helps us learn how to improve our documentation. 

1. [Installing Mellis](#installing-mellis)
    * [for Windows](#mellis-on-windows)
    * [for MacOS](#mellis-on-macos)
    * [for Linux](#mellis-on-linux)

2. [Your First Wallet](#your-first-wallet)
4. [Where to Get `MEL`](#where-to-get-mel)

---
## Installing `Mellis`

If you are an absolute beginner, skip to the section covering your specific OS ([Windows](#mellis-on-windows), [Linux](#mellis-on-linux), [MacOS](#mellis-on-macos)). If you'd like you can install a specific release from https://github.com/themeliolabs/mellis/releases/, though that is not recommended unless you know what you are doing.


### `Mellis` on Windows

The following steps might vary depending on your browser of choice. The gifs below were recorded for firefox, though the steps should be very similar no matter your browser. 

Fist Download [Mellis for windows](https://github.com/themeliolabs/mellis/releases/latest/download/mellis-windows-setup.exe)
Below, you'll see my download begin, I click "Save to files", then the download completes in a little bubble at the top of the screen. Your download might complete in a different location. In any case, clicking on the file should run `mellis-windows-setup.exe`

<img src="images/windows/_step1.gif"  height="400"/>


If you are presented with the screen above, don't worry, `Mellis` does not contain mallicious code and you can safely click `more info` and then `run anyway`

<img src="images/windows/_step2.gif"  height="400"/>

Finally, windows will ask you if you want to run the program click `yes`. At this point the installer will start, click `next` twice. The installer might take a second to complete. 

<img src="images/windows/_step3.gif"  height="400"/>

After it's finished, you have installed `Mellis` and you have a shortcut on your desktop!

Now go to the next section [Your First Wallet](#your-first-wallet)

---
### `Mellis` on Mac

To complete installation you will need a browser, in the gif below was recorded using safari. 

<img src="images/windows/_Macos.gif"  height="400"/>

Fist Download [Mellis for MacOS](https://github.com/themeliolabs/mellis/releases/latest/download/mellis.dmg), you'll see the download gets moved into the application tray. 

Open `mellis.dmg` once the download completes

In the window that opens up drag the `Mellis` icon into the `Applications`. Double click `Applications` and find `Mellis`. 
Right click `Mellis`, find and click `open` at the top of the menu

 If you see the "Are you sure" message, click "yes"



You've now successfully installed `Mellis` on your mac. 

Now go to the next section [Your First Wallet](#your-first-wallet)

---
### `Mellis` on Linux

This process is a little more advanced and you'll need a terminal and [Flatpak](https://flatpak.org/setup/) to complete it.

Once you are sure flatpak is installed run this script to install `Mellis`

```
cd /tmp
curl -L https://github.com/themeliolabs/mellis/releases/latest/download/mellis.flatpak -o mellis.flatpak
flatpak install mellis.flatpak
```

Once this is done you can either find `Mellis`, a link should have been added to your application menu, or you can run 


```
flatpak run org.themelio.Wallet
```

That's it! Now go to the next section [Your First Wallet](#your-first-wallet)




## Your First Wallet

When you first open Mellis you'll be presented a screen to either create a new wallet, or import a secret key

For now, let's create a new wallet and call it `test-wallet3`.

<img src="images/readme/create-wallet.gif"  height="400"/>

Now that we have this new wallet, we need some assets to fill it.


## Where to get `MEL`

First let's copy our wallet address. To do that, click the receive button and then click `copy`.

<img src="images/readme/receive-coins.gif"  height="400"/>

You can now paste it a message to your MEL-rich friend and hope they give you some, or you can hop over to our [Discord](https://Discord.gg/kNeBHn2B) where we're happy to give MEL to our beta-testers.


---

That's it! At this point you should have some mels in your wallet. If you have any questions, please ask in our [Discord](https://Discord.gg/kNeBHn2B)