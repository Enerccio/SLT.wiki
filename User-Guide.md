**This guide is for version 0.3.1 and up unless mentioned otherwise!**

# Installation

## Plugin Installation

Download plugin for your IDE from releases and install it via file.

_ie_ File->Settings->Plugin, click on gear icon and then 'Install plugin from disk' 
and then select the downloaded zip (do not unzip the zip)

_You no longer need different plugin versions!_

Continue with installation of SDK below:

## Windows

### Automatic Download

- In the IDE open `Settings > Languages & Frameworks > Common Lisp SDKs`, then click on `Download New SBCL SDK (Windows Only)`

![](https://i.imgur.com/rN74PL3.png)

- It just works!&trade; --Todd Howard (cca 2015, colorized)

### Manual Installation

- Download SBCL from http://prdownloads.sourceforge.net/sbcl/sbcl-2.3.0-x86-64-windows-binary.msi and install it. 
- Download quicklisp from https://beta.quicklisp.org/quicklisp.lisp and save it to some folder, in my example `D:\lisp`
- Start command line and navigate to folder with `quicklisp.lisp` (ie in my example `D:\lisp` (`D:` and `cd lisp`))
- Type `sbcl` - it should be on path if you installed it via msi binary
- Type `(load "quicklisp.lisp")` and press enter

![]( https://i.imgur.com/RxDraZX.png)

- It should end with `T`. Then type `(quicklisp-quickstart:install)` end press enter. After download it should look like this:

![](https://i.imgur.com/uGAT6vz.png)

- Quicklisp is now installed in your home directory (`C:\Users\<name>\quicklisp`)

- In the IDE open `Settings > Languages & Frameworks > Common Lisp SDKs`, then click on `Add New SBCL SDK` 

![](https://i.imgur.com/QZa9MAk.png)

- Then locate sbcl.exe for SBCL executable.

![](https://i.imgur.com/MRoOQBY.png)

- You can do same with SBCL.core file but it is optional, alternatively you can supply your own core. Then find your `setup.lisp` inside `quicklisp` folder in your home and add it to the sdk. Should look like this when filled:

![](https://i.imgur.com/0cdfN8U.png)

- Clicking on `Verify SBCL SDK` will download all necessary libraries requires and will verify the SDK. Wait until verification is finished, it can take some time to download all dependencies. Click `Save` and then `Apply` to add your SDK.

- Then go to `Languages And Settings > Common Lisp SDK` and click the refresh icon and select your installed SDK from the menu and hit `Apply`

_This is a change from 0.3.0! to accommodate deprecated `Project` setting_

![](https://i.imgur.com/qmCBHXX.png)

- Done!

## Mac 

### User submitted guide from @chlebik

* Install *SBCL* by simply using *brew*

```bash
brew install sbcl
```

* Second step is to install *QuickLisp*. The [official site](https://www.quicklisp.org/beta/#installation) has a detailed instruction just for 
MacOS users. Below I'm presenting the steps I've taken to install it.

```bash
curl -O https://beta.quicklisp.org/quicklisp.lisp       # Best way is to download to your home directory
curl -O https://beta.quicklisp.org/quicklisp.lisp.asc
gpg --verify quicklisp.lisp.asc quicklisp.lisp          # Did not work due to missing gpg command, but that's not critical
sbcl --load quicklisp.lisp                                       
```

After issuing last command REPL is opened, and installation is as simple as just following the instructions. The ones that are mentioned in the Windows installation section seems to be exactly the same as for MacOS.

* In order to setup the plugin you need to add *SBCL* to the list of the existing SDKs, the same way as in the Windows installation steps. **IMPORTANT!** Even after I've added *SBCL* executables to the config, provided *QuickLisp* path, verifying the  whole thing, Intellij still did not was able to see the SDK in the toolbar or specific SDK config. I had to restart  IDE in order for it to refresh the list. After that, *SBCL* is present in the SDK lists, and can be chosen as a default one. 

## Linux

### Repository Installation

Installing SBCL from repo works and usually all you need to enter into path is sbcl. Install quicklisp via 

`$ curl -o /tmp/ql.lisp http://beta.quicklisp.org/quicklisp.lisp`

`$ sbcl --no-sysinit --no-userinit --load /tmp/ql.lisp --eval '(quicklisp-quickstart:install :path "~/.quicklisp") --quit`

To set up SDK, follow `Windows` guide above but usually if sbcl is in path, simple `sbcl` is all that is required. Quicklisp path must be filled though, which, if you used previous commands to install quicklisp is `~/.quicklisp/setup.lisp`.

# Usage

To unlock most potential out of plugin you have to start sbcl instance. This is done on Common Lisp toolbar, green icon "Start SBCL Instance".

![](https://i.imgur.com/jAmXpID.png)

You can stop the instance by following red button. If you get this error you need to setup SDK, see above.

![](https://i.imgur.com/Cdf7aMb.png)

## How to..

### ...open REPL?

Click on the "Create Lisp REPL" `+` button in `Common Lisp` toolbar.

![](https://i.imgur.com/y8Emb7M.png)

To evaluate expression add one blank line at the end. You can use arrows to get to previous expressions and such.

![](https://i.imgur.com/fy19YeL.png)

**new from 0.5.1**

You can click on result to see it in inspector.

![](https://i.imgur.com/rGi0Bvy.png)

### ...create lisp file?

Right click on folder and then "New > Asdf system/Common Lisp Lisp File/Common Lisp CL File" to create basic template

![](https://i.imgur.com/Eu3s9Uu.png) 

### ...evaluate lisp file?

Right click on a file in project explorer and pick Evaluate File option:

![](https://i.imgur.com/xztgECF.png)

![](https://i.imgur.com/JYRjkcC.png)

Alternatively, you can right click in any opened file and then select "Evaluate Current File"

![](https://i.imgur.com/9Rd9LDs.png)

### ...evaluate expressions?

There are options when you right click:

- `Evaluate Selected Region` will evaluate selected region as an expression. You can evaluate parts of toplevel expressions and inside comments.
- - Default key combination: **Ctrl+Alt+R**

- `Evaluate This S-Expression` will evaluate S-Expression cursor is in. Only right this expression will be evaluated, not whole toplevel. Will also select the evaluated expression.
- - Default key combination: **Ctrl+Alt+F**

- `Evaluate Previous S-Expression` will evaluate S-Expression left of cursor. Will also select the evaluated expression.
- - Default key combination: **Ctrl+Alt+E**

- `Evaluate Next S-Expression` will evaluate S-Expression to the right of the cursor. Will also select the evaluated expression.
- - Default key combination: **Ctrl+Alt+Q**

![](https://i.imgur.com/1SGXsy8.png)

### ...debug my code?

As of 0.3.0, only interactive debugger is implemented. If failure happens, `SBCL Debuggers` panel will be selected and `Debugger #N` will be there:

![](https://i.imgur.com/1SGXsy8.png)

You can select actions what to do on the left. If actions require parameters you will be prompted to input them:

![](https://i.imgur.com/Z9MwGfo.png)

You can also click on frames to see variables. Click on frame will also open up source location, if available.

*this example is from linux where I have SBCL sources available*

![](https://i.imgur.com/djA7qJs.png)

![](https://i.imgur.com/dEFEuCQ.png)

You can use `Frame REPL` to evaluate code in that frame. Alternatively, you can click on locals to enter inspector:

![](https://i.imgur.com/8JlJ1kR.png)

In inspector you can click on more links and/or use arrows to move in history. Refresh will refresh inspector contents on change. 

### ...learn more about a symbol? 

Hovering over a symbol will show documentation retrieved from SBCL:

![](https://i.imgur.com/N47S3lS.png)

### ...macroexpand?

**new from 0.5.1**

You can macroexpand by right clicking in editor in a form and then choose _Macroexpand_ option. Result will be show in the popup.

### ...go where symbol has definition?

Ctrl+Click on a symbol will open new editor with a file containing source, if there is such file

### ...get context help?

When you are typing, you get automatic contextual help of available functions and macros

![](https://i.imgur.com/cP5Wao1.png)

### ...search symbols?

Shift+shift gives context help. 

![](https://i.imgur.com/gr36SGi.png)

### ...change colors of elements?

For coloring to work completely, SBCL has to be running. This is also reason default color preview in Jetbrains IDE won't preview correctly. 

- Open the Settings Menu,
- Navigate to Editor > Color Scheme > Common Lisp
- Change colors to your liking (if need more help check Intellij help)

![](https://i.imgur.com/188AOEc.png)

### ...change indentation settings?

You can change some indentation settings for every common lisp project in "Settings > Editor > Common Lisp Indentation"

![](https://i.imgur.com/9ecm8YX.png)

Or you can also change project specific ones in "Editor > Common Lisp Indentation (Project)"

_This is a change from 0.3.0! to accommodate deprecated `Project` setting_

![](https://i.imgur.com/K9YKDhO.png)

If "Apply indentation rules" is checked, SLT will try to indent according to simplified slime indentation rules. It will also work with user generated macros and their `&body` argument position.

### ...show threads?

Click on `Lisp Instance Information` 

![](https://i.imgur.com/NKpwFxR.png)

You can select a thread and stop/kill it with buttons. 

### ...show argument list? 
If you are inside function call, you can press `Ctrl+P` to show argument list:

![](https://i.imgur.com/at6SfNv.png)

### ...enable spell checking?

**new from 0.4.0**

Spell checking is enabled by default but file has to be under content root (File>Project Structure>Modules) 

## Other Implementations

**new from 0.4.0**

SLT works with these implementations to a degree: SBCL, ABCL, CCL, Allegro CL, CMUCL. Each version is configured as SDK. You can check [FEATURES.md](https://github.com/Enerccio/SLT/blob/master/FEATURES.md) file to see which parts of SLT are supported for that implementation.

### What about roswell?

You can use roswell in case of binary executable for executable path. Just use `ros run` instead of path to `sbcl` and it will work just fine. 

## Common Lisp Hyperspec integration

**new from 0.5.0**

You can open CLHS tab to see hyperspec (Of course, you need internet because CLHS is not distributed). Alternatively, you can right click on any symbol to search it via `Show Symbol In CLHS` or if you have cursor in symbol you can press default `Ctrl+Alt+H`.

Example:

![](https://i.imgur.com/MCwSTEU.png)