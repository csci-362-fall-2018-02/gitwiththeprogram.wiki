I'm going in a large amount of detail here, because the amount of time I've put into this, and what I've went through to get it this far is substantial. I'm hoping it will make up for our lateness, because I don't believe there has been a lack of effort. We simply got hit with something that was far more complicated than we anticipated.  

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

4) Go to Android Studio, select 

... got other QT libraries through apt-get
... app compiles, can't get VM working. Trying to set up VM.
... can't seem to get VM functioning. It'd be a VM within a VM so I'm unsurprised. Attempting to use phone
... getting permission errors related to USB access via necessary adb tool, added  "SUBSYSTEM=="usb", ATTR{idVendor}=="0bb4", MODE="0666", GROUP="plugdev" to 51-android.rules in /etc/udev/rules.d where "0bb4" is your usb hub's vendor ID (found using lsusb) - didn't work.
... giving up on VM functionality decide to get my phone working
... still getting permission errors, unsure if it's occurring because of the passthrough from the host to VM or something else
... attempt to deploy, but the APK doesn't support my architecture, it claims. Except that's wrong because I'm running it on my phone right now.
... instead of directly deploying to my device, I deployed the apk to a file, and manually transferred it to my device

IT WORKED

...except I still can't get the testing running. Playing around with android studio, but because of how they designed their project android studio does NOT like it. 
...configure QtCreator, which seems to be running their build script, which is failing.