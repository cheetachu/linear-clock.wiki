# 2024-06-07

Various sleep mode changes:
* Fixed a bug where the separator was one hour off from where it should be during night mode.
* Modified sleep mode so after the last waking hour, the clock changes so the first hour shown is the first hour of sleep.
* Added color scheme for night mode.

***

Being able to see where the clock starts and ends is essential to read it correctly, but sometimes wasn't clear from a distance, or if there's a glare. The last colored box of the clock was changed to be slightly brighter to aid in reading it during bad conditions.

# 2024-06-06

Changelog created. Stuff happened before this, but it shall be lost to history.

***

Exactly on the hour, a 0% filled box can be confused for 100% if someone isn't paying attention. This could potentially cause someone to be an hour off. The following changes have been made to improve this.
* Unfilled sections of boxes now start darker and gradually becomes lighter as the box fills.
* A minimum fill of 3% was set.

***

`hideHelp` option was added. When added to the URL, the help link will not be shown.

***

Added day of week to digitial clock display.