Use Synaptics Touchpad Scroll in VMware Guest
=============================================

Updated Andrew Zabavnikov fix to work also with VMware Player.

1. First fix the registry: http://blog.alexou.net/2010/07/scrolling-in-gtk-apps-with-synaptics-driver [regedit, navigate to HKEY_LOCAL_MACHINE\SOFTWARE\Synaptics\SynTPEnh and create a new DWORD called UseScrollCursor with a value of 0.]
2. http://superuser.com/questions/131297/use-synaptics-touchpad-scroll-in-vmware-guest/683726#683726

To use with VMware Workstation:

> vmware_scroll_start.exe

To use with VMware Player:

> vmware_scroll_start.exe 0

NB: Compiled with VS C++ 2010, so "Package redistribuable Microsoft Visual C++ 2010" needed if you use provided .exe (run the corresponding executable when a VM is running).

Frequently asked questions
--------------------------

Q: Does vmware_scroll_start.exe make permanent changes to Windows?
A: No. It injects hook.dll into the running VMware window (via SetWindowsHookEx, see InjectDll in hook/hook.cpp) and subclasses that window. Nothing is written to the registry or to disk; the change lives only in that VMware process's memory. The only lasting change in this setup is the registry edit in step 1, which you make yourself in regedit.

Q: Do I always need to run vmware_scroll_stop.exe?
A: Only if you want to restore the original scrolling behavior while VMware keeps running. vmware_scroll_stop.exe calls UnmapDll() (hook/hook.cpp), which restores the window's original procedure and unloads hook.dll. Closing VMware (or restarting Windows) has the same effect: the injected code disappears together with the process.

Q: Do I have to run vmware_scroll_start.exe again after restarting a VM or VMware?
A: Yes. Since the effect is in-memory only, run vmware_scroll_start.exe (or vmware_scroll_start.exe 0 for Player) each time you start VMware.