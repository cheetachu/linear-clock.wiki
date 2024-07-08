Customization options can be set through the URL.

# Start and End Hours

The first and last hour to show on the clock.

The clock shows only your specified hours normally, to give you a good sense of progression of your waking day.

You can set it to whatever you want. The clock also allows wrapping across days (such as from 10 PM to 2 PM the next day), which may be useful for night owls or night shift workers.

## `startHour`

A number between 0 and 23. This defines the first hour to show in a day.

Default: 6

## `endHour`

A number between 0 and 23. This defines the last hour to show in a day. If this is a smaller number than `startHour`, the clock will wrap across days.

Default: 22

Example: https://cheetahchu.github.io/linear-clock/?startHour=6&endHour=22

# Separators

Separators are the white lines that divide the days into chunks.

## `separators[]`

Change separator locations. Each hour must be between 0 and 23, and between `startHour `and `endHour`.

A separator will appear _before_ the specified hour box, as this is when the hour begins.

Defaults: 9, 12, 17

Example: https://cheetahchu.github.io/linear-clock/?separators[]=7&separators[]=10&separators[]=18

## `separators`

If true, shows separators that divide certain groups of hours. Not to be confused with `separators[]`.

Default: true

Example: https://cheetahchu.github.io/linear-clock/?separators=false

# 12/24-Hour Clock

## `hour12`

If set to true, the standard 12-hour AM/PM clock is used.

Default: false

Example: https://cheetahchu.github.io/linear-clock/?hour12=true

# Appearance Mods

## `help`

While true, a help link appears on the page. Set to false for a cleaner interface.

Default: true

Example: https://cheetahchu.github.io/linear-clock/?help=false

## `digital`

While true, a standard digital clock with time and date is visible. If set to false, it is hidden.

Default: true

Example: https://cheetahchu.github.io/linear-clock/?digital=false

## `fillMode`

When set to true, the clock will try to fill as much available space as possible. This is useful in widgets.

Default: false

Example: https://cheetahchu.github.io/linear-clock/?fillMode=true

## `background`

If set to true, the standard dark background is present. Setting it to false will make the background transparent.

This will not work for standard browsers, but is useful for using Linear Clock in widgets.

Default: true

Example: https://cheetahchu.github.io/linear-clock/?background=false

# Screen Burn Mitigation

Older displays may be vulnerable to images burned into the screen if the same thing is displayed for long periods of time. To help mitigate (but not eliminate) the risk, the pixels of the clock subtly shift back and forth over long periods of time.

## `wiggle`

While true, pixel-shifting is enabled.

Default: true

Example: https://cheetahchu.github.io/linear-clock/?wiggle=false