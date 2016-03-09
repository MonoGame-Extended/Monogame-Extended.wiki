This guide is about building the MonoGame PCL found in the [Dependencies folder](https://github.com/craftworkgames/MonoGame.Extended/tree/develop/Dependencies) of the project.

**Note**: This is NOT a guide about building MonoGame.Extended from source. You won't need this guide unless you're trying to update the dependencies.

One of the challenges with using MonoGame is getting your project set up so that you can separate platform-specific and platform-independent code. One way, which we are using with MonoGame.Extended since all of our code is completely cross-platform, is to compile against a PCL ([Portable Class Library](https://msdn.microsoft.com/en-us/library/gg597391)). Instead of creating a platform specific binary of MonoGame.Extended for each platform, a cross-platform library is used and the platform specific code is substituted in later. A PCL, or Portable Class Library, is created through a certain set of tools such as [Visual Studio](https://www.visualstudio.com)) on Windows, [Xamarin Studio](https://xamarin.com/studio) on Windows and Mac, or by [MonoDevelop](http://www.monodevelop.com)) on Windows, Mac and Linux. Since PCLs are designed to be cross-platform they can be created with one toolchain and used through a different toolchain.

With MonoGame, making a PCL isn't so easy since a large amount of platform-specific code is mixed in with other code, so you can't (at the moment) make a PCL of MonoGame directly. There are a few other issues as well, but I won't go into those. The solution to this is to use a tool to scrape all of the platform-specific implementation details from, in this case, MonoGame.WindowsGL. Simon Jackson (aka @DDReaper) originally chose the WindowsGL version of MonoGame because it is the most tested version at this moment, among other reasons.

The first step in generating a PCL is to install the required tools. They should come by default with Visual Studio and Xamarin Studio, but on Linux you have to install them from Mono. To install Mono on a specific Linux distribution follow [their directions on the Mono website](http://www.mono-project.com/docs/getting-started/install/linux/).

The important packages to install are `mono-complete`, which installs the complete mono runtime and development tools (including the tools in `mono-devel` if I remember correctly), and also the `referenceassemblies-pcl` package, which installs tools and references required for PCL generation and usage.

Next, clone down the copy of [MonoGame from GitHub](https://github.com/mono/MonoGame) that you want to generate a PCL for. Remember that a PCL that is generated will probably only be usable with binaries made from that exact same commit. 

After you have cloned the repository, follow the MonoGame build instructions and use Protobuild to generate the set of .sln files and .csproj files for your platform. Open up the solution, then compile it.

Finally, you need a copy of @Ark-kun's [Piranha tool, which "chews" binaries to make them into PCLs](https://github.com/Ark-kun/Piranha). Download a copy of his repository from GitHub, then build it. Take the built executable and drop it and assorted files into a folder inside of your copy of the MonoGame source. This should be located at `ThirdParty/Piranha`, and an example can be seen [in @WardBenjamin's fork of MonoGame in the PCL_v3.4 branch](https://github.com/WardBenjamin/MonoGame/tree/PCL_v3.4/ThirdParty/Piranha).

Next, add either the [GenerateMonoGamePCL.cmd](https://raw.githubusercontent.com/WardBenjamin/MonoGame/PCL_v3.4/ThirdParty/Piranha/GenerateMonoGamePCL.cmd) or [GenerateMonoGamePCL.sh](https://raw.githubusercontent.com/WardBenjamin/MonoGame/PCL_v3.4/ThirdParty/Piranha/GenerateMonoGamePCL.sh) script to the same folder that you added the Piranha binary to. You can also run the script inside of those files directly from command line.

The last step is to run this script. After it has completed, you should have a working PCL binary. I tested the v3.4 version that I made against the WindowsGL and Linux versions of MonoGame.

If you want to download an example, or to quickly generate a MonoGame 3.4 PCL, I have a branch set up for that on GitHub, in my fork of Monogame. All of my code should be able to be found in [@WardBenjamin's PCL_v3.4 branch](https://github.com/WardBenjamin/MonoGame/tree/PCL_v3.4).

Once MonoGame 3.5 is released, these instructions should be updated, as well as the PCL branches.