# webOS File Manager (`com.file.manager.webos`)

A webOS file manager and utility suite built on webOS Terminal, with a sidebar containing File Manager, Terminal, HTML Viewer, Media Player, Image Viewer, Text Editor, HTTP Server, and a Cydia/Zebra-style IPK installer UI.

## Preview Images

![Preview 1](https://raw.githubusercontent.com/abhilashabhinavk43-netizen/WebOS_apps/main/WebOS-File-Manager/1.png)
![Preview 2](https://raw.githubusercontent.com/abhilashabhinavk43-netizen/WebOS_apps/main/WebOS-File-Manager/2.png)
![Preview 3](https://raw.githubusercontent.com/abhilashabhinavk43-netizen/WebOS_apps/main/WebOS-File-Manager/3.png)
![Preview 4](https://raw.githubusercontent.com/abhilashabhinavk43-netizen/WebOS_apps/main/WebOS-File-Manager/4.png)
![Preview 5](https://raw.githubusercontent.com/abhilashabhinavk43-netizen/WebOS_apps/main/WebOS-File-Manager/5.png)

## Read Me First: Fixing "App Is Not Loading" Error

If the app does not load properly:
1. Open **Homebrew Channel → Settings** and select **System reboot** to restart the TV.
2. After the TV reboots, reopen **Homebrew Channel** and wait until it finishes loading.
3. Go to **Settings**, turn **off** failsafe mode (otherwise you will not get full access and can only write to `/tmp` in RAM), and make sure **Telnet** is turned on if needed.
4. Open **webOS File Manager**, wait until it moves past the splash logo to the next screen, press the **Back** key on your remote, and fully close the app by clicking the **dustbin (trash) icon**.
5. Reopen **webOS File Manager** and wait for it to load. This clears temporary caches/files so the app opens normally.

## Functions

* Sidebar navigation with **File Manager**, **Terminal**, **HTML Viewer**, **Media Player**, **Image Viewer**, **Text Editor**, and **HTTP Server**.
* Tap `.ipk` files to install packages through a Cydia/Zebra-style installer interface.

## Warning

* This app only works on **fully rooted webOS devices**.
* Make sure you do not have the **Developer Mode** app installed.
* **Never** overwrite system partitions or delete core system folders such as `bin`—doing so can brick your TV. Provided as-is with no responsibility for damages.
