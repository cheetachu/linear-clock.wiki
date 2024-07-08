Customization options can be set through the URL.

# Start and End Hours

The first and last hour to show on the clock.

The clock shows only your specified hours normally, to give you a good sense of progression of your waking day. By default, it's set from 6 AM to 10 PM. 

You can set it to whatever you want. The clock also allows wrapping across days (such as from 10 PM to 2 PM the next day), which may be useful for night owls or night shift workers.

## `startHour`

A number between 0 and 23. This defines the first hour to show in a day.

## `endHour`

A number between 0 and 23. This defines the last hour to show in a day. If this is a smaller number than startHour, the clock will wrap across days.

Example: https://cheetahchu.github.io/linear-clock/?startHour=6&endHour=22

# Separators
Separators are the white lines that divide the days into chunks. By default, they split times at 9 AM, 12 PM, and 5 PM.

## `separators[]`

Change separator locations. Each hour must be between 0 and 23, and between `startHour `and `endHour`.

A separator will appear _before_ the specified hour box, as this is when the hour begins.

Example: [https://cheetahchu.github.io/linear-clock/?separators[]=7&separators[]=10&separators[]=18](https://cheetahchu.github.io/linear-clock/?separators%5B%5D=7&separators%5B%5D=10&separators%5B%5D=18)

## `hideSeparator`

If true, all separators are hidden.

Example: https://cheetahchu.github.io/linear-clock/?hideSeparators=true

# 12/24-Hour Clock

## `hour12`

If set to true, the standard 12-hour AM/PM clock is used. A 24-hour clock is default.

Example: https://cheetahchu.github.io/linear-clock/?hour12=true

## `hideHelp`

A help link appears on the page by default. For a cleaner interface, you can set `hideHelp` to true and the link won't appear.

Example: https://cheetahchu.github.io/linear-clock/?hideHelp=true

## `hideDigital`

By default, a digital clock with the current date is shown. If set to true, the digital time and date will be hidden.

This is useful if being used in a widget where the time and date is already available elsewhere.

## `fillMode`

When set to true, the clock will try to fill as much available space as possible. This is useful in widgets. This is disabled by default.

Example: https://cheetahchu.github.io/linear-clock/?fillMode=true

## `background`

By default, there is a dark background behind the clock. If `background` is set to false, it is replaced by a transparent background. This is useful if the clock is being used in a widget.

Example: https://cheetahchu.github.io/linear-clock/?background=false

## `wiggle`

By default, the elements in the clock subtly wiggle by a few pixels over long periods of time, to help reduce (but not necessarily eliminate) screen burn risk. Wiggle can be disabled by setting this to false.

Example: https://cheetahchu.github.io/linear-clock/?wiggle=false