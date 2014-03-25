Bricklayer is coded in C# using the XNA game framework. The below steps will guide you through installing XNA into your version of visual studio, getting the repo onto your machine, and running the game.

## Step 1: Install XNA
Your installation instructions will be different depending on the version of Visual Studio installed.

**A. I have Visual Studio C# 2010 or older**

Good news, this will be simple!

1. Download [Microsoft XNA Game Studio 4.0](http://www.microsoft.com/en-us/download/details.aspx?id=23714) and install it.

2. Verify it's installation by opening visual studio, clicking _"New Project"_, then selecting "Templates > Visual C#", and checking if _"XNA Game Studio" _exists below it.


**B. I have Visual Studio 2012 or 2013**

Visual Studio 2012 and later does not support XNA, _however_, it is possible to install it via some workarounds.

1. Use the unofficial installer found [here](https://msxna.codeplex.com/releases). This will be the fastest way to install it. Select the version for your visual studio and follow the steps inside.
   Alternatively, follow the steps in [this StackOverflow question](https://stackoverflow.com/questions/10881005/how-to-install-xna-game-studio-on-visual-studio-2012/10881007#10881007)

2. Verify it's installation by opening visual studio, clicking _"New Project"_, then selecting "Templates > Visual C#", and checking if _"XNA Game Studio" _exists below it.


**C. I do not have Visual Studio, or do not have the correct version installed**

1. Download and install _"Visual Studio Express 2013 for Windows Desktop"_ from the [Visual Studio downloads ](http://www.visualstudio.com/downloads/download-visual-studio-vs)page.

2. Follow the steps in part B of this section for installing XNA in Visual Studio 2013.

## Step 2: Open the solution

You may now clone or download the project as a zip. Once you have the code on your machine, open `Source\Bricklayer.sln` with visual studio.

If you want to run the server and client simutaniously, you must right click on "Solution "Bricklayer", "Properties", then go to "Common Properties > Startup Project". You may now choose "Multiple Startup Projects". Set the Server to start first, and the client to start second.
