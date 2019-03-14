# mariadb-connector-c

This repository contains a copy of the mariadbclient library that is compatible with iOS, along with the associated headers. I put this on github because it can be somewhat complicated to get the binary build. However, I'm not a very active user of the library, and it may be outdated. Below is the process I used to build the library; if you are looking to update, please send PRs of the updated library to this repository!

This tutorial is modified from [this project](https://github.com/ketzusaka/mysql-connector-c). I'll give my appreciation to the author.

## Building mariadbclient

Before starting, make sure you have cmake installed. I used homebrew to install my version:

```
brew install cmake
```

We'll want to start off by building an Xcode project. This gives us some familiar territory to work in:

```
cmake -G "Xcode" -DCMAKE_OSX_ARCHITECTURES="x86_64"
```

The use of the x86_64 architecture seems required to get the library to build the right x86_64 symbols (I don't think i386 is needed in most situation), even though we'll be changing how it's built inside the project.

After cmake finishes, open up the project file that it generated, 'mariadb-connector-c.xcodeproj'. Change the target to 'mariadbclient'; we don't care to build anything but the client library.

Click on the project file. Make sure that the project is selected in the left pane, and not one of the targets. Go to Build Settings, and find the Base SDK setting. Change this to "Latest iOS". 

MariaDB connector/c requires libcurl library that doesn't exists in iOS by default, though it exists in macOS. For that reason, we need to generate libcurl for iOS first. I followed [this project](https://github.com/sinofool/build-libcurl-ios) to build the library. The building script is also in my project's root folder.

If you tried to build the library now for a simulator it would work, but it would only contain symbols for the 64-bit simulator, which isn't enough to actually deploy the library. We actually need to build two separate libraries and then combine them in the end. We'll start with the simulator library. 

Return to the project's Build Settings. Change the Architectures setting to "Standard". Unfortunately the targets each have their own setting, but they don't really need to, so lets delete the target-level settings. Click on the "mariadbclient" target, then select the Architectures setting, and press the delete key. This will delete the target-level setting, and it will use the project-level setting. Repeat this for all other targets. Though it's not necessary to modify all targets' architectures, just in case any errors occur. 

As static libraries for iOS require bitcode compile flag, we need to open the project's Build Settings, search "Other C flags" and add "-fembed-bitcode" into debug and release section of __related targets__.

Next we're going to change our build to use Release builds. Click on on Scheme dropdown on the top left, and go to "Edit Scheme...". Switch the "Build Configuration" to "Release", and click Close.

Then ensure you have a Simulator selected for the build destination, and perform the build! All the dependencies should build and then "mariadbclient". Now the library has been built and exported to the `libmariadb/Release-iphonesimulator/` dictionary. For example:

```
~/Downloads/mariadb-connector-c-3.0.8-src/libmariadb/Release-iphonesimulator/libmariadbclient.a
```

Run this path into the file command:

```
file ~/Downloads/mariadb-connector-c-3.0.8-src/libmariadb/Release-iphonesimulator/libmariadbclient.a
```

And make sure the output looks similar to this:

```
~/Downloads/mariadb-connector-c-3.0.8-src/libmariadb/Release-iphonesimulator/libmariadbclient.a:	current ar archive random library
```

This verifies that you have a library with both the x86_64 architectures in the library.

Next up is the arm64 build for installation on real devices (I think armv7 is useless now, unless you want to make it capable with iPhone 5s and earlier models). Switch your build destination from the simulator to "Generic iOS Device", __go to mariadbclient's build setting page, search "x86" and replace all "x86_64" with "arm64" in the "Release" item of both "Other Librarian Flags" and "Preprocessor Macros"__, and run the build command again.  Now the location should be similar to:

```
~/Downloads/mariadb-connector-c-3.0.8-src/libmariadb/Release-iphoneos/libmariadbclient.a
```

Run this through the file command and ensure the output is similar to this:

```
~/Downloads/mariadb-connector-c-3.0.8-src/libmariadb/Release-iphoneos/libmariadbclient.a:	current ar archive random library
```

The last step is merging these two files. Creating a combined file in your current directory would look something like this:

```
lipo ~/Downloads/mariadb-connector-c-3.0.8-src/libmariadb/Release-iphonesimulator/libmariadbclient.a ~/Downloads/mariadb-connector-c-3.0.8-src/libmariadb/Release-iphoneos/libmariadbclient.a -create -output libmariadbclient.a
```

Remember, you'll need to change the input libraries to match where they live on your machine.

Lastly, let's check that our created file has the appropriate architectures. Running file on it should look something like this:

```
file libmariadbclient.a
libmariadbclient.a: Mach-O universal binary with 2 architectures: [x86_64:current ar archive random library] [arm64:current ar archive random library]
libmariadbclient.a (for architecture x86_64):	current ar archive random library
libmariadbclient.a (for architecture arm64):	current ar archive random library
```

## __Notes__

Please note that libmariadbclient requires libiconv library, so you need to add libiconv.tbd into `Linked Frameworks and Libraries` in General page of the project.

Please let me know if you have any trouble going through this process!
