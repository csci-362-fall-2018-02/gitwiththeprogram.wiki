# John's Story

I'm going in a large amount of detail here, because the amount of time I've put into this, and what I've went through to get it this far is substantial. I'm hoping it will make up for our lateness, because I don't believe there has been a lack of effort. We simply got hit with something that was far more complicated than we anticipated, and something I believe is outside the scope of what could be expected of students in this course.

Stage 0:

1) Working as a team, we all got the code downloaded, dependencies installed, etc
2) On different machines, we continued to progress trying to understand the larger process, and working through the issues for several hours. 
3) No progress is made, compilation is taking very long, we're not getting anywhere.

Stage 1: Successful maps.me compilation

Steps I tried:
1) Downloaded git repo... stuff we've already done
2) Downloaded Android studio.
3) Went to Sdk manager, downloaded newest Sdk, the Ndk, google play services, Android 9.0 (Pie)... other dependencies.
4) Created an AVD
5) Updated the maps.me, built-in android config tool to point to the Android Sdk and Ndk's full paths
6) run the android build outside android studio
7) import the omim/.../android folder as an android studio project
8) let it build, contemplate configuring the faster indexing, don't because it's 1am
9) Click the run tab, set the modules correctly... boom

This got maps.me running, but only in a non-functional manner. Actually, it was launching correctly it just wasn't functioning. The fact that this occurs at the login screen, which is typically when authentication will occur with the proprietary server, meant that I had most likely been successful at this stage, and thus should move on. This is due to the fact that maps.me is the proprietary upstream to Maps, if I can get one, I should be able to get the other... right? 

Stage 2: Environment Rebuild

My next steps were to address some larger hardware/system issues. I had been testing on my laptop. My laptop which has: broken USB ports, a broken touchpad, and most importantly - overheating issues. I could not compile the codebase in a timely manner without fixing it. And, if I was to make progress, I couldn't be waiting 45 minutes between compilations. No, seriously, 45 minutes to compile, just to have the compilation not work. That's not acceptable. Plus my laptop was at about 86 degrees celsius. That is not sustainable.

Additionally, I have to think for more than myself. The easy solution here would be to set it up on my own Arch Linux desktop, because since I built that entire system manually, working with it is comparatively much simpler. But, I needed to find a process that I could replicate to help my team, therefore I had to do it on basically a stock ubuntu uninstall. However, my laptop, because of the previous issues, is simply unfit for this process, therefore:

1) Grabbed ubuntu VM, create new VM in my QEMU+KVM environment, with system access for performance
2) Tried to boot it using the standard emulated graphics, the performance is unusable, probably hardware related
3) Decided to pass it my GTX 750 card as I do with my windows VM (PCI Passthrough using UEFI via OVMF)
3) Got it to boot, but it's unstable
4) Switched it from the open source driver to the nouveau driver
5) Doesn't boot, try Chrooting in from a live disk to repair it there,the driver isn't enabled.
6) Decide to copy over my "high-performance" windows VM settings, to isolate variables
7) Reinstall the OS again, keep it with the nouveau driver
8) Make some edits removing the workarounds I had to do to trick windows to let me virtualize it
9) Now I have a very high performance Ubuntu VM

One important note - since I completed this stage, it would be possible for me to set up a collaborative compilation machine, that others can SSH into, run code on, access remotely. Even VNC into, if they needed. This would basically enable us to all use my machine as a build environment. A build server? Because this is a VM I'm okay with doing whatever to it. Anyway, point is, this is another avenue for victory that has opened up. 

Stage 3: Retry, and a step-by-step 

0) Uninstall and delete everything you had before as necessary

1) This time, pull the actual Maps repository, not maps.me, directly from its gitlab source.
      git remote add -m master master https://gitlab.com/axet/omim.git
      git pull master
      git submodule update --init --recursive
      (expect 1.7 gigs of data)

2) Get ALL dependencies, first this involves getting all android related dependencies 
      get android studio if you don't already have it, unzip it, install with defaults
         run it with "studio.sh"
         open up the subfolder of the git repo called "android" - it should have a special icon on it
         AS(android studio) is gonna run, and do a ton of things
      when it's done on the top right there's an SDK manager icon, open it
      install all the dependencies from there 
         Google play services, the NDK, Android API 9.0, CMake, Build tools 27, Api 26, whatever else
      when all that's done, close the sdk manager, open up the AVD manager and create yourself a
      a virtual machine. Test it.

      Apparently you can't run a hardware-accelerated VM in a VM. Prepare for things to be very slow, or
      unusable. You can always just test on your phone though! Personally I prefer that it's more fun.

      if android asks you to install missing things, say yes.
      if you're prompted to update any versions please dont :(

3) Get QT
      download from the website, its a .run file
      make it executable and run it (yeah apparently its that easy)
      pick version 5.5
      open it, make sure it works

   .... I also had to get the other QT libraries through apt-get

4) Go to Android Studio, select the proper build module (googleDebugRelease) and build it. This took my Ryzen 2600x + 16GB ram machine 1hr 15 minutes, so be aware it might take a while.

You should be able to deploy it to a device and it should run. SHOULD. But that didn't work for me.

ISSUES:
  * Their NDK settings seem to be misconfigured. The APK does not claim to support x64 architecture yet will run on my x64 device.
  * Their project build script will not function properly. 
  * The dependencies they list are incomplete, even after locating several that were needed but omitted from the repository the build script does not function.
  * The project structure they've set up seems to be incompatible with android studio's larger systems at play, this is what is halting me from employing their testing suites.
  * When utilizing the suggested IDE QtCreator, the project still fails to build
  * When utilizing the suggested IDE QtCreator, all the suggested dependencies, and manipulation of all possible build flags, the build script still fails to function.
  * When removing the QtCreator, and operating only via command line utilities and minimal manual dependencies in a clean environment, the build script will not run. 
  * It's behavior suggests the build script is dependent on a particular version of a compiler, or otherwise, yet the version is supplied nowhere for any such thing.
  * They possess no documentation as to the project internals that we have been made aware of. 
  * The project runs on significantly a outdated build tools and gradle version.

In my final semi-working process, I set up an alternate build system, using android studio, that bypasses the supplied build system. I found multiple dependencies that were not listed, and added them. Then, because of misconfigured settings and a misconfigured structure in the project, I had to bypass android studio's deployment system and manually download the APK to my computer. Email it to my device. Install it, and run it. This method will not allow debugging, nor will it allow running "native" tests.

Considering all the issues mentioned above, it's no surprise that this process took has taken several days putting solid hours each day. I've enjoyed the work, but considering my experience I think it's fair to say that this is well beyond the scope of this class. I'm confident I can eventually get my own system set up, given enough time. And, as with what I've mentioned above, I can set up some form of a method which will allow my classmates to contribute and subsequently, we could complete the assignment. However, I question how realistic that could be, and what cost it would require. 


# Lauren's Story

After several hours spent trying to build the Maps source code (see John's story above), I wasn't even getting as far as my teammates, whose code would at least start compiling. I had to deal with various issues resulting from a lack of hard disk space, a partially installed MySQL Server that refused to purge, and a library called boost that I was apparently missing. After John had so many issues with Maps, I decided to try to build the source code for Anki, our original choice of project, just to see if it would be any easier.

* I managed to get rid of MySQL Server 5.7 (which was throwing up errors every time I tried to install something) after perusing a lot of StackExchange pages. I wasn't able to successfully reinstall it without getting the same errors, but I decided to ignore that for now.
* I installed Python 3.7 from source (Anki requires it). This went relatively smoothly. I learned about the configure/make/make install sequence.
* I installed Qt 5.9.0 (Anki requires it) from a .run file downloaded from the Qt website. The installer had a GUI and took a long time, but went smoothly.
* I installed the open source media player mpv (Anki requires it) using Ubuntu's apt package tool. This went smoothly.
* Finally, I installed the LAME MP3 encoder (Anki requires it) using apt. No issues.
* Then I had to install six Python packages via easy_install (had to go to an Anki "requirements.txt" file to find out which ones). This went smoothly.
* I installed PyQt via the Pip package manager for Python.
* I cloned the Anki repository.
* I ran the build script ./tools/build_ui.sh. No errors!
* I ran the file ./runanki. Got an error because it couldn't find the module _sqlite3.
* Following some GitHub forum advice, I installed libsqlite3-dev via apt-get, then reran the ./configure script for Python with the option --enable-loadable-sqlite-extensions. Then did make and make install again.
* Retried ./runanki. This time got an error because it couldn't find the decorator package for Python. I thought  I'd installed that in an earlier step. Sigh. When I try to reinstall, I'm told it's already installed.
* I tried installing the decorator package with Pip specifically for Python 3.7: python3.7 -m pip install decorator. That seemed to work.
* ./runanki again. This time it can't find pyaudio. Try to install it as in the previous step, but get a confusing error message. Learn that pyaudio isn't compatible with Python 3.7 yet. Great.
* I download Python 3.6 through apt-get. Try to install pyaudio with python3.6 -m pip install pyaudio. Same error message. 
* At this point I realize there's probably a lot of things I don't understand about how Anki is looking for Python, what version it's using, etc. I give up since it's been two and a half hours and I have a lot of other work to do.