Welcome to the Peng!Shop wiki!

# Why making this project?

This is a personal project of mine because I am unhappy with the current situation of package managers on Linux as a whole and I wanted to learn rust-lang.  

Here are a few examples regarding the package managing situation:  

## Gnome-Software
Looks nice and I like it a lot but I don't like it's Windows like update screen during reboot.  
Also you can not install libraries as easy as you can do with desktop applications.  
Like installing a dedicated version of python3 because it is simply not exposed in the UI or any version of openjdk for example.  

Furthermore I am unhappy with the amount of settings it allows the user to tweak.  
Like how to deal with the solver of your native package manager.  
There are situation where chaining the vendor, downgrading or maybe even architecture changes are required to make an update working.  
Like a Python3 based application initially being build as `x86_64` but later on being changed to `noarch` as it is just a Python app.  
You as the end user can not change it. If any of the above is required the update will just fail silently or with a notification that the update could not be made.

## KDE's Discover
Similar to gnome software as you can't search for libraries to install using the UI.  
Same solver issues as Gnome-Software plus the update widget is not updating flatpaks or snaps installed in your system only the native packages and there is no user available setting to change this.  
On SteamOS for example it just opens discover directly where it suddenly can update flatpaks...?

## YaST Software
Is basically fine regarding searching and installing software/libraries and also it plays nice with the zypper solver.   
But it is not very eye-canny and has no support for flatpak, snapcraft or AppImages.

## Octopi
Not very eye canny.  
AUR support is a bit wonky.

## Packagekit
Which is what Gnome-Software and Discover are based on.  
This one has very varying feature support for native package manager, see solver issue above.  

Peng!Shop will not be based on Packagekit (maybe an optional backend in the future if there might be any demand for it) as by this I would run into the very same issues I'd like to escape with this project.

## Zypp-GUI
Only has support for zypper and is not a manager on its own but rather a UI based update tool for zypper.  
Also it is GTK3 based and looks strange on a Qt desktop but on the other hand makes full use of zyppers solver.  
But also no flatpak, no snapcraft and no AppImage support

## GTK vs Qt
As mentioned above I like the look and feel of Gnome-Software but using a GTK app on a Qt Desktop just looks strange.  
This is why Peng!Shop aims to support a UI for each Toolkit to make it look native on any DE/WM.  
GTK3 and Qt5 are planed as well but for now I am focusing on GTK4, Qt6 and a terminal based interface.

# Design principles
To over come the above shortcomings Peng!Shop will be made very modular to support a solid base to allow building custom UIs.
Also to easily support various package managers at once.

There are three layers (top to bottom):

## Layer 1 - Interface
Everything suffixed by -interface-<what-ever> is the layer the user interacts with.  
By this it is not important if it is a TUI (terminal user interface) or a GUI (Graphical User Interface) as the interface communicates with layer 2.

## Layer 2 - Backend
Layer 2 is a generic backend every user interface should be written too.  
The backend then decides on it's own which component of layer 3 it will require to perform the user requested task.  

By this I want to allow the distribution maintainers to provide a set of default configurations on how it (The Peng!Shop Backend) should work with the solver and which package managers should be active by default.  
Plus additional settings by the user itself in case the user is unhappy with the defaults of the maintainers. (Ofc on their own risk)

## Layer 3 - Package manager
The 3rd and last layer is an implementation of the actual package manager.  
It will be allowed to have various package manager backend active by default.  
For example if the user want, native package, flatpak, snapcraft and AppImage support all at once.  
Yes it is also planed to integrated AppImage Hub.

### Summary:
The interface communicates with the backend and the backend with the respective package manager implementation.  
To over come the missing packages eg openjdk, python3.xx in the software catalogue of other apps there will be two categories of apps: Libraries and Desktop applications.  

Yes this is a very ambitious project I know.  
But maybe I also come to the conclusion in the course of this project that it might be better practice to improve the existing solutions.