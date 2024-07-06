Customization options can be set through the URL.

# Start and End Hours

## `startHour`

A number between 0 and 23. This defines the first hour to show in a day.

## `endHour`

A number between 0 and 23. This defines the last hour to show in a day. If this is a smaller number than startHour, the clock will wrap across days, which may be helpful for people with night shifts.

Example: https://cheetahchu.github.io/linear-clock/?startHour=6&endHour=22

# Separators
Separators divide up chunks of the day with lines. By default, they group morning, afternoon, and evening. 

## `separators[]`

Change separator locations. Each hour must be between 0 and 23, and between `startHour `and `endHour`.

Separators will appear _following_ the hour you specify.

Example: [https://cheetahchu.github.io/linear-clock/?separators[]=7&separators[]=10&separators[]=18](https://cheetahchu.github.io/linear-clock/?separators%5B%5D=7&separators%5B%5D=10&separators%5B%5D=18)

## `hideSeparator`

If true, all separators are hidden.

Example: https://cheetahchu.github.io/linear-clock/?hideSeparators=true

# 12/24-Hour Clock

## `hour12`

If set to true, the standard 12-hour AM/PM clock is used. A 24-hour clock is default.

Example: https://cheetahchu.github.io/linear-clock/?hour12=true

## `hideHelp`

If set to true, the help link will not appear.

Example: https://cheetahchu.github.io/linear-clock/?hideHelp=true
