<p> </p>
<table width="100%">
    <tr>
        <td><img src="images/icons/home.png" align="absmiddle" alt="Home"><a href="Home" title="Home"><strong>  Home</strong>
</a></td>
        <td><img src="images/icons/news.png" align="absmiddle" alt="News"><a href="News" title="News"><strong>  News</strong>
</a></td>
        <td><img src="images/icons/screenshots.png" align="absmiddle" alt="Screenshots"><a href="Screenshots" title="Screenshots"><strong>  Screenshots</strong>
</a></td>
        <td><img src="images/icons/downloads.png" align="absmiddle" alt="Downloads"><a href="Downloads" title="Downloads"><strong>  Downloads</strong>
</a></td>
        <td><img src="images/icons/documentation.png" align="absmiddle" alt="Documentation"><a href="Documentation" title="Documentation"><strong>  Documentation</strong>
</a></td>
        <td><img src="images/icons/community.png" align="absmiddle" alt="Community"><a href="Community" title="Community"><strong>  Community</strong>
</a></td>
        <td><img src="images/icons/get-involved.png" align="absmiddle" alt="Get-Involved"><a href="Get-Involved" title="Get Involved"><strong>  Get Involved</strong>
</a></td>
    </tr>
</table>

* Common
<ul>
    <li><a href="#DESCRIPTION">DESCRIPTION</a></li>
    <li><a href="#USAGE">USAGE</a></li>
    <ul>
        <li><a href="#FirstStart">First Start</a></li>
        <li><a href="#DesktopOrganisation">Desktop Organisation</a></li>
        <ul>
            <li><a href="#HorizontalLayout">Horizontal Layout</a></li>
            <li><a href="#VerticalLayout">Vertical Layout</a></li>
            <li><a href="#G2likeLayout">G2like Layout</a></li>
        </ul>
        <li><a href="#RootMenu">Root Menu</a></li>
        <ul>
            <li><a href="#PersonalApplications">Personal Applications</a></li>
            <li><a href="#XDGApplicationMenus">XDG Application Menus</a></li>
            <li><a href="#Configuration">Configuration</a></li>
        </ul>
        <li><a href="#Bindings">Bindings</a></li>
        <ul>
            <li><a href="#PersonalApplications">Personal Applications</a></li>
            <li><a href="#XDGApplicationMenus">XDG Application Menus</a></li>
            <li><a href="#Configuration">Configuration</a></li>
        </ul>
    </ul>
    <li><a href="#UnInstallFNS">Uninstalling Fvwm-Nightshade</a></li>
    <li><a href="#Tips">Tips</a></li>
</ul>
* [Installation/Deinstallation](Installation "How to install/deinstall Fvwm-Nightshade")
* [Tools](Tools "Used Tools in Fvwm-Nightshade")

****

<h2><a name="DESCRIPTION">DESCRIPTION</a></h2>
**Fvwm-Nightshade** aims to be a lightweight but feature rich and good looking configuration of Fvwm. It contains many useful things to make work and life easier with a flavour of a modern desktop. In this document you find how **Fvwm-Nightshade** is constructed, how to handle it, its’ bindings and how you can customize it (e.g. new themes or layouts).

<h2><a name="USAGE">USAGE</a></h2>

<h3><a name="FirstStart">First Start</a></h3>
**Fvwm-Nightshade** checks while your first login if ~/.fvwm-nightshade exist. If not a setup dialog appears where you can change things like used theme and font, which layout, default terminal and browser you want.

After clicking "Apply & Save" your settings will be activated and **Fvwm-Nightshade** is ready to use. If you want to change the settings again you can do that over the menu point
```
Configuration -> Fvwm-Nightshade -> Fvwm-Nightshade-Setup
```

<h3><a name="DesktopOrganisation">Desktop Organisation</a></h3>
Three different desktop layouts available:
* Horizontal (default)
* Vertical
* G2like (Gnome 2 based)

You can change it via Fvwm-Nightshade-Setup or over the menu
```
Configuration -> Fvwm-Nightshade -> Decorations -> Layouts
```

Below each layout is described in detail.

<h4><a name="HorizontalLayout">Horizontal Layout</a></h4>
The *Horizontal Layout* has 3 elements at  the top of the screen. It consists from left to right.

#####_The "Global Iconman" Taskbar_
It is a vertical growing winlist holding each window on the current page as a horizontal bar labeled with the name and the title of each window. It moves down if the mouse hovers over the right vertical bar labeled with "Global Iconman". If the mouse hovers over one of the horizontal bars the 
window related to this bar gets the focus.

There are some mouse bindings available:
* double clicking or scroll down on a bar iconify the window
* double clicking or scroll up on a bar deiconify the window
* right clicking  on a bar opens a windows operation menu

#####_The Pager_
It is a miniature illustration of the 4 virtual desktop pages (4x1) with mini windows. By clicking on each of the 4 segments you can change the page. Also you can move each window from one page to another with holding down the middle mouse button. If you hover over a mini window it shows the name 
and the title of it.

There are also some key combinations available:
* _Shift-Ctrl_ and _Arrow_ key right/left switch to the next/previous page.
* _Shift-Ctrl_ and _number_ 1-4 switch to page 1-4.
* _Shift-Alt_ and _Arrow_ key right/left moves the active window to the next/previous page.
* _Shift-Alt_ and _number_ 1-4 moves the active window to page 1-4.

#####_The Panel_

It contains from left to right:
* The root menu. It opens by left clicking the **Fvwm-Nightshade** icon.
* The systemtray with application applets. The amount of visible applets depends on the screen width. If more applets in the systray than representable a bar on the left and right side appears while hovering over the left or right end of the tray. With scrolling the mouse wheel you can move throug 
the applets.
* A cpu graph with percentage.
* A Clock and date applet.

The maximum size of a window is limited by Fvwm it’s EwmhBaseStruts. So it will maximum growing underneath the horizontal elements. You can use _Alt-F11_ to grow the window to the whole screen.


<h4><a name="VerticalLayout">Vertical Layout</a></h4>
The **Vertical Layout** has 3 elements on the right side of the screen. It consists from above to below:

#####_The Panel_

It contains from above to below:
* A Clock and date applet.
* A cpu graph with percentage.
* The systemtray with application applets. The amount of visible applets depends on the screen width. If more applets in the systray than representable a bar on the left and right side appears while hovering over the left or right end of the tray. With scrolling the mouse wheel you can move through 
the applets.
* The root menu. It opens by left clicking the **Fvwm-Nightshade** icon.
* The winlist. It opens a window with all windows by left clicking on the winlist icon.

#####_The Pager_
It is a miniature illustration of the 4 virtual desktop pages (2x2) with mini windows. By clicking on each of the 4 segments you can change the page. Also you can move each window from one page to another with holding down the middle mouse button. If you hover over a mini window it shows the name 
and the title of it.

There are also some key combinations available:
* _Shift-Ctrl_ and _Arrow_ key right/left/up/down switch to the next/previous/upper/down page.
* _Shift-Ctrl_ and _number_ 1-4 switch to page 1-4.
* _Shift-Alt_ and _Arrow_ key right/left/up/down moves the active window to the next/previous/upper/down page.
* _Shift-Alt_ and _number_ 1-4 moves the active window to page 1-4.

#####_The "Global Iconman" Taskbar_

It is a vertical growing winlist holding each window on the current page as a horizontal bar labeled with the name and the title of each window. It moves down if the mouse hovers over the left vertical bar labeled with "Global Iconman". If the mouse hovers over one of the horizontal bars the 
window related to this bar gets the focus.

There are some mouse bindings available:
* double clicking or scroll down on a bar iconify the window.
* double clicking or scroll up on a bar deiconify the window.
* right clicking  on a bar opens a windows operation menu.

The maximum size of a window is limited by Fvwm it’s EwmhBaseStruts. So it will maximum growing left to the vertical elements. You can use _Alt-F11_ to grow the window to the whole screen.


<h4><a name="G2likeLayout">G2like Layout</a></h4>
The **G2like** layout is based on the Gnome 2 layout. It consist two panels - one on the top and one on the bottom of the screen.

#####_The Top Panel_

This panel contains from left to right:
* The root menu. It opens by left clicking the **Fvwm-Nightshade** icon.
* The personal/favorite menu. It opens by left clicking the bookmark icon.
* The systemtray with application applets. The amount of visible applets depends on the screen width. If more applets in the systray than representable a bar on the left and right side appears while hovering over the left or right end of the tray. With scrolling the mouse wheel you can move through 
the applets.
* A cpu graph with percentage.
* A Clock and date applet.
* The Exit menu. It opens by left clicking the exit icon.

#####_The Bottom Panel_

This panel contains from left to right:
* The "Show desktop" button. It iconify/deiconify all windows on the current page.
* The "Global Iconman" Taskbar. It is a winlist holding each window on the current page as a horizontal bar labeled with the name and the title of each window. If the mouse hovers over one of the horizontal bars the window related to this bar gets the focus.  
    There are some mouse bindings available:
    - double clicking or scroll down on a bar iconify the window.
    - double clicking or scroll up on a bar deiconify the window.
    - right clicking  on a bar opens a windows operation menu.

* The Pager. It is a miniature illustration of the 4 virtual desktop pages (4x1) with mini windows. By clicking on each of the 4 segments you can change the page. Also you can move each window from one page to another with holding down the middle mouse button. If you hover over a mini window it shows the name and the title of it.  
    There are also some key combinations available, too:
    - _Shift-Ctrl_ and _Arrow_ key right/left switch to the next/previous page.
    - _Shift-Ctrl_ and _number_ 1-4 switch to page 1-4.
    - _Shift-Alt_ and _Arrow_ key right/left moves the active window to the next/previous page.
    - _Shift-Alt_ and _number_ 1-4 moves the active window to page 1-4.

The maximum size of a window is limited by Fvwm it’s EwmhBaseStruts. So it will maximum growing inbetween the two panels. You can use _Alt-F11_ to grow the window to the whole screen.

<h3><a name="RootMenu">Root Menu</a></h3>
The Root menu is the main menu of *Fvwm-Nightshade*. You can call it in different areas with mouse or key combinations:
* In the root area with left click or with _Alt+F1_ or with the left _Window_ key.
* In each window area or in an iconified windows with _Alt+left click_.

<h4><a name="PersonalApplications">Personal Applications</a></h4>
The Personal Applications menu is for your favorite applications. As you open it the first entry is a FvwmScript tool to choose applications from the application menus found on the system.

#####_Add an application_

1. In the "Menu Folder" list choose a menu.
2. In the "Menu Entries" list choose an application.
3. Click on the "Add" button and the app appears in the "Personal Entries" list.
4. To finish your selection click on the "Save" button.

#####_Remove an application_

1. Choose an app to remove in the "Personal Entries" list.
2. Click on the "Remove" button - the selected app disappears from the list.
3. To finish your remove action click on the "Save" button.

<h4><a name="XDGApplicationMenus">XDG Application Menus</a></h4>
Below of the Personal Applications menu all XDG related application menus found on the system are listed. No, not all. Only the important ones. You can configure the choice with "Regenerate (XDG) Menu".

<h4><a name="RegenerateXDGMenu">Regenerate (XDG) Menu</a></h4>
The "Regenerate (XDG) Menu" point is to reconfigure or refresh the XDG application menus after software installation. 

<table>
    <tr>
        <td><img src="images/icons/note.png" align="middle" alt="Note" </td>
        <td>If you want icons infront of the app names you should change the default entry of "Converted Icon directory" from ~/.fvwm/icons to ~/.fvwm-nightshade/icons because then the converted icons won't stored in Fvwm-Nightshades user home.</td>
    </tr>
</table>

How to use it see the fvwm-menu-desktop manpage or clicking on the "Help" button.

<h4><a name="Configuration">Configuration</a></h4>
In this menu you find parts to configure the look and feel of **Fvwm-Nightshade**. But also some tools for Gtk and Qt applications.

#####_Fvwm_
Here you can configure the animation how windows iconify/deiconify and how FvwmForm windows appear (font, color, background).

#####_Fvwm-Nightshade_
Here you can configure the background, which theme you want, the look of your Gtk and Qt applications and the base settings of **Fvwm-Nightshade**.

#####_System_
Here you can configure the keyboard, mouse, xscreensaver and, if you have a multi cpu system your CPU settings.

<h4><a name="Help">Help</a></h4>
In this menu you’ll find many helps for Fvwm (websites, manpages), **Fvwm-Nightshade** and other programs like manpage viewers, online helps, etc.

<h4><a name="FvwmModules">Fvwm Modules</a></h4>
In this menu you can start and stop Fvwm modules on the fly.

<h4><a name="WindowOperations">Window Operations</a></h4>
**Fvwm-Nightshade** have different "WinOops" menus. You can call them on different places but here you find all of them ^^.

<h4><a name="LockScreen">Lock Screen</a></h4>
If you have configured xscreensaver you can activate the lock screen by clicking this menu point. Or with the keyboard shortcut _Alt+Ctrl+L_.

<h4><a name="RunCommand">Run Command</a></h4>
If you want to run a program you can open a mini window by clicking to enter your command. Or with _Alt+F2_.

<h4><a name="Terminal">Terminal</a></h4>
This menu point opens your favorite terminal set with **Fvwm-Nightshades** base setup.

<h4><a name="Quit">Quit</a></h4>
This menu gives you the possibility to restart, refresh, quit, suspend or hibernate **Fvwm-Nightshade**.

<h3><a name="Bindings">Bindings</a></h3>
**Fvwm-Nightshade** has some bindings for mouse and keyboard combinations. There are some for general and for theme related purpose. 

Below they are all listed.

<h4><a name="Mouse">Mouse</a></h4>
Mouse bindings are assigned to areas:

#####_Root Area_
Button 1:   Root menu.

Button 2:   Window list.

Button 3:   Desktop menu.

#####_Windows Area_
Button 1:   Root menu with ALT + click.

Button 2:   Drag + ALT moves window, raise or lower with ALT + click.

#####_Windows Decoration Area_
######Titlebar, corners and sides
Button 1:   Drag moves window, maximize on double click.

Button 2:   Drag moves window, raise or lower with click.

Button 3:   WindowOpsTrimmed menu with click, MenuWindowOpsFull menu with ALT + click.

Button 4/5: Rolling wheel on titlebar up/down shades/unshades.

######Left Button
Button 1: shows WindowOpsTrimmed menu.

Button 2: shows Move to page menu.

Button 3: shows WindowOps group menu.

######Close Button
Every button closes the window.

######Maximize Button
Button 1: maximize window.

Button 2: maximize window vertically.

Button 3: maximize window horizontally.

######Minimize Button
Button 1: iconify window.

Button 2: iconify group of same window resources.

Button 3: iconify/deiconify group of same window resources.

#####_Anywhere_
Button 4/5: Switch to page left/right with Shift-Ctrl + rolling wheel up/down anywhere.

Button 4/5: Switch with active window to page left/right with Shift-Alt + rolling wheel up/down anywhere.

#####_Help_
With Shift-Ctrl-Alt + Click you get a help of each mouse binding. For example you hold Shift-Ctrl-Alt + click on the minimize button and get a messagebox with all minimize bindings.

If you want to change them you have to edit the bindings in your favorite theme. Create a "themes" folder in the <user> directory and copy the complete theme directory into it. You can rename the theme folder or leave it as is. Then open the "decor" file and edit the mouse bindings. After loading your 
customized theme by clicking its name in
```
Configuration -> Fvwm-Nightshade -> Decoration -> Decors
```

you have it ^^




<h4><a name="RegenerateXDGMenu">Regenerate (XDG) Menu</a></h4>
<h4><a name="RegenerateXDGMenu">Regenerate (XDG) Menu</a></h4>
<h4><a name="RegenerateXDGMenu">Regenerate (XDG) Menu</a></h4>
