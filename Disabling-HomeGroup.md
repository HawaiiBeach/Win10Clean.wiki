# About
HomeGroup can be disabled without any side effects.

### Notes
+ It is **important** that you leave your current home group first (if you've created / joined one) or else HomeGroup wont disable.
+ When performing Windows updates, certain updates may re-enable HomeGroup.

### Oh, no! I forgot to leave my home group!
Fix:
1. Open a privileged command prompt window
2. Type in `sc config "HomeGroupProvider" start= auto`
3. Now to enable the service type in `sc start "HomeGroupProvider"`, this re-enables HomeGroup
4. Now click on the home group icon found on the file explorer side bar > `Change HomeGroup settings` > `Leave the homegroup...` > `Leave the homegroup`
5. Now use Win10Clean to disable HomeGroup once and for all.