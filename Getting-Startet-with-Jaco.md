What is accomplished so far:

You should have installed the drivers and maybe the firmware: If that is not the case start [HERE](https://github.com/8ware/KP-GDV/wiki/Install-Jaco-Arm)

Now you should be able to use Jacosoft to connect to the arm and use the software to make it move a little.


NEXT is to make our own software connect to the arm.

What we need to do that:

kindrv has two mayor dependencies, both are available for linux and windows
One is Boost, which you can download in version 1.57 [HERE](http://sourceforge.net/projects/boost/files/boost/1.57.0/) visit the official [Website](http://www.boost.org/) too.
You need to build the libraries first.
#FIRST PART - BOOST#

**Windows:** execute the bootstrap.bat file

then run the bjam.exe via console, according to google some parameters may be necessary. it worked fine for me with bjam only.

Now in ...\boost_1_57_0\stage\lib you can find all libs you may need.

**Linux:** I did not test it with linux but i think the bootstrap.sh file is your friend and should do something similar to the .bat file. that should generate something bjam.exe like in the Linux-verse. Run it and is should be similar to the windows stuff.

#THE SECOND PART - LIBUSB#

is to get usblib up and running. Download is available [HERE](http://sourceforge.net/projects/libusb/). here too we need to build the lib files first. The extraction should be obvious. Again Windows:

**Windows:**
in the msvc folder find the matching visual studio version of the libusb static project. Launch it and build the project. Your generated lib is now at libusb-1.0.19\Win32\Debug\lib in case your build target was debug... otherwise it is in Release/lib... Copy that file to a place where your compiler should find it.

In your Visual studio Project you will have to make that .lib file a dependency. Right click your project -> Properties -> Linker -> Input -> Additional Dependencies and add the libusb-1.0.lib . using the .dll didn't work for me. The .exe file will need the .dll file anyways.


**Linux:**
I see makefiles in the libusb files, It would be nice if someone else could write this part of the tutorial.

The Linux Users should know how to do the equivalent / to tell their compiler what is needed. I Guess it is something with a Make File.


**Both:**
To test if that worked so far create a new Project or use anything you have already.

     #include <iostream>           // std::cout
     #include <memory>             // std::unique_ptr
     #include "libkindrv\kindrv.h" // KinDrv::JacoArm

     int main(int argc, char* argv[])
     {
	     //KinDrv::init_usb();
	     try{
		  auto arm = std::unique_ptr<KinDrv::JacoArm>(new KinDrv::JacoArm());
	     }
	     catch (KinDrv::KinDrvException e){
		  std::cout << e.what() << std::endl;
		  return 0;
	     }
	     std::cout << "Arm found!" << std::endl;

	     return 0;
     }

Use the code above and add anything that pops errors to the project. First of all you will need the kindrv, which I forgot to mention earlier. In the Jaco_Resources Folder which was provided [HERE](https://cloudstore.zih.tu-dresden.de/public.php?service=files&t=3ad0ae227d101c32d7c0afd6718cedc9) in Jaco_Resources\GetMyApple is a folder libkindrv. Copy the whole folder to your Project folder. In Visual Studio I had to add kindrv.h and .cpp and exception.h and .hpp in order to get this to work.

Now after all of that the arm should be found and connected... however it is not confirmed via a test yet.

Wednesday

After a long time of debuging and search i found out, that libusb doesn't support all drivers out of the box. Again thats a Windows Driver Issue, It could work with linux.

**Windows:**
I Downloaded [THIS](http://zadig.akeo.ie/) Tool. Run the .exe and click options -> "list all devices".
The jaco arm should appear in the dropdown menu. Select winusb and start the process (replace driver)
After this the arm will be recognized. Jacosoft will still work after this.
With all that said and done I hope we are ready to start the real work.