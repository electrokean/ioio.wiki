#The IOIOLib Library#

##Overview##

IOIOLib is an Android library, which enables your Android application to control the IOIO board. It exposes a set of Java interfaces, covering the various features of the board. When you build your application, IOIOLib gets packages into your target `.apk` file, so your application is stand-alone and does not require any further installation on the Android device that runs it. The entire code is pure Java, depending solely on the standard Android 1.5 (or later) framework.

IOIOLib is all documented in standard Javadoc format, and this documentation is intended to be comprehensive and be used as the reference while coding. In this User Guide, we try to cover usage of the library from a common use-cases approach rather than be 100% formal.

The library is organized in several Java packages. The `ioio.api` package contains all the public API for controlling the IOIO. This is the package your application will be using. The `ioio.impl` package contains the implementation of these interfaces and is not intended to be used directly. The `ioio.util` contains useful utilities that may make your life a little easier when writing IOIO applications, but do not provide core functionality. At the time of writing this, this package only contains a single class, serving as a base class for your IOIO-based application, which automatically handles proper connection / disconnection to the IOIO board in response for application events.

If you are not familiar with Android application development and/or have not yet setup your development environment, the [IOIO Beginner's Guide page][/ytai/ioio/wiki/IOIO-Beginner's-Guide] will provide some useful information.

##Obtaining and Using IOIOLib##
IOIOLib can be downloaded from this link, along with some other resources.
<http://codaset.com/ytai/ioio/source/master/raw/release/IOIO-V10.zip>
You probably care only about the stuff that is under `software/IOIOLib`.
We're only going to cover usage with Eclipse here, with the assumption that users not using Eclipse for Android application development probably know what they're doing :)

- Extract `software/IOIOLib` to somewhere where you normally want to keep your Android projects.
- Import it into Eclipse using File > Import... > General > Existing Projects into Workspace..., then choose the IOIOLib directory you just created and click Finish.
- Reference it from your application project, according to [these instructions](http://developer.android.com/guide/developing/projects/projects-eclipse.html#ReferencingLibraryProject)
- Make sure your application declares using the `android.permission.INTERNET` permission. This can set by opening the `AndroidManifest.xml` file found at your project's root, going to the Permissions tab > Add... > Uses Permission > Select `android.permission.INTERNET`under "Name".
- Make sure you enabled USB debugging on your Android device, by going to Settings > Applications > Development > Enable USB Debugging.

##The `IOIO` Interface##
The `IOIO` interface is the heart of the IOIOLib. An instance of this interface represents a physical IOIO board, and through its methods you can control its various functions, such as reading or writing values to individual physical pins.

###Creating a `IOIO` Instance###
In order to create an instance of `IOIO`, you should use the `IOIOFactory.create()` method.
Simply call:
    IOIO ioio = IOIOFactory.create();
The call will return immediately, providing you with a valid instance. However, this instance is not yet usable, and any attempt to use it will throw an exception. A connection with the board must first be created, by calling:
    ioio.waitForConnect();
This call will block until the board is powered, physically connected via USB and establishes communications with your application (if it doesn't, make sure you've got USB debugging turned on).

##Using the `AbstractIOIOActivity` Utility##