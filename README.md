# Armored-Warfare-Lutris
Armored Warfare Lutris
:

Wine/Proton compatibility – the current runner may not handle the game's launcher or anti-cheat correctly.

DXVK/VKD3D issues – DirectX translation can cause crashes when the game initializes its graphics.

Missing dependencies – particularly Visual C++ runtimes.

Anti-cheat or launcher compatibility – the game may load its files successfully but fail when initializing gameplay.

Let's narrow it down before changing too many settings.

Try these fixes in order
1. Change the Wine runner
In Lutris:

Right-click Armored Warfare.

Select Configure → Runner options.

Change Wine version to System (Staging) if available.

If that doesn't work, try a recent Wine-GE runner.

Save and launch again.

There is a community-tested Armored Warfare workaround specifically recommending System Wine Staging or WineHQ Staging for the newer launcher. 

Reddit

2. Check the graphics settings
Under Configure → Runner options:

Try these settings:

Setting

Test setting

DXVK

Enabled

VKD3D

Disabled

Esync

Disabled

Fsync

Disabled

AMD FidelityFX

Disabled

These are diagnostic settings, not guaranteed fixes. Change one at a time.
First test: switch away from GE-Proton
In Lutris:

Right-click Armored Warfare → Configure.

Open Runner Options.

Select System Wine Staging, if available.

Leave DXVK enabled.

Leave VKD3D disabled.

Save and launch.

If System Wine Staging isn't available, install a Wine Staging runner through Lutris's runner manager.

Important: Don't delete your existing Wine prefix. We want to preserve your current installation.

2. Check for an AMD driver crash
Immediately after the game closes, run:


bash
sudo dmesg -T | grep -iE 'amdgpu|gpu reset|ring timeout|fault'
Look for:

ring gfx timeout

GPU reset

amdgpu: ERROR

VM fault

There are reports of Armored Warfare crashing on AMD GPUs under Linux, including suspected graphics-driver issues. One suggested diagnostic is checking for AMDGPU ring timeouts. 

Steam Community

3. Check Vulkan
Run:


bash
vulkaninfo --summary
Make sure it identifies your RX 6900 XT and RADV driver.

4. Get the actual crash log
Run:


bash
lutris -d
Reproduce the crash and copy the final 40–60 lines.
Step 1: Try Wine Staging
A documented workaround for the standalone launcher specifically recommends:

System Wine Staging

WineHQ Staging

The author reports that one of these was necessary to get the newer launcher working. 

Reddit

Don't delete your existing prefix.

Step 2: Check Visual C++ runtime
The newer launcher has had reports of failing to initialize because Visual C++ wasn't installed correctly. 

Reddit

In your Lutris prefix, check whether the Microsoft Visual C++ 2015–2022 x64 runtime is installed.

Step 3: Check AMD Vulkan
Run these commands:


bash
vulkaninfo --summary

bash
rpm -qa | grep -iE 'mesa-vulkan|vulkan-loader'
This will help establish whether Nobara is exposing the correct AMD Vulkan driver.
Try this first: install Visual C++ runtime
In Lutris:

Right-click Armored Warfare.

Select Winetricks.

Select your existing game prefix.

Choose Install a Windows DLL or component.

Find and install vcrun2022.

Let it finish, then restart Lutris.

Don't install it into a different prefix.

Second: change the Wine runner
There is a specific workaround for the standalone Wishlist Games launcher:

Documented workaround
System Wine Staging

WineHQ Staging

The reported installation procedure uses a clean Wine prefix and one of those staging runners. 

Reddit

For now, test changing your existing Lutris runner to System Wine Staging.

Third: check whether the game is crashing in AMD graphics initialization
Run:


bash
sudo dmesg -T | grep -iE 'amdgpu|gpu reset|ring timeout|fault'
If you see GPU resets or ring timeouts, we'll investigate Mesa/RADV.

One last diagnostic
I'd like to see the actual Lutris output.

Run:


bash
lutris -d
Launch the game, wait for it to disappear, and copy the last 40–60 lines.
