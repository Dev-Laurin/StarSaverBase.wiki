The workaround that works now in latest 2020.2 versions:

1. Press [Load Default Layout]
2. Unity copies the correct default layout to CurrentLayout-default.dwlt
3. Unity complains that it still cannot load the layout
4. Copy the now correct CurrentLayout-default.dwlt somewhere
5. Press Quit
6. Unity corrupts the file during quitting
7. Copy back the correct CurrentLayout-default.dwlt
8. Start Unity again 

See this thread: https://forum.unity.com/threads/can-not-launch-unity-due-to-failed-to-load-window-layout.694450/ 