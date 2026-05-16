## NAME

dashboard — tiny dashboard widget for Bash

![screensot](screenshot.png)

## SYNOPSIS

```bash
#!/bin/bash

DASHBOARD_COLORS=1  # enable ANSI colors
source dashboard.sh

# example widgets, they can be sourced from other files
disk_widget() { df -h | head -n 5 ; }
cpu_widget()  { top -b -n 1 | head -n 5 ; }
net_widget()  { ifconfig | head -n 5 ; }

widget 2    2  40% 30% "Disk" disk_widget
widget 42%  2  40% 30% "CPU"  cpu_widget
widget 2   40% 80% 30% "Net"  net_widget

# place curor below the last widget for clean exit
print_at 1 $((DASHBOARD_BOTTOM)) ''

```

## DESCRIPTION

A lightweight terminal dashboard engine that renders multiple widgets  
(Disk, CPU, Network, etc.) in fixed or percentage‑based regions of the screen.

It provides:

- widget placement using X/Y/W/H coordinates  
- Percentage‑based layout that adapts to terminal size  
- ANSI‑safe rendering (color codes do not break alignment)  
- Bordered widgets with clean `.----.` / `'----'` framing  
- Automatic interior padding  
- Independent widget processes (each widget is just a function)  

## WIDGET MODEL

A widget is simply a Bash function that outputs content to stdout.

```
my_widget()
{
echo "Line 1"
echo "Line 2"
echo "Line 3"
}
```

The engine handles:

- borders  
- padding  
- ANSI‑safe alignment  
- clipping  
- placement  

You handle only the content.

## LAYOUT ENGINE

Widgets are placed using:

```
widget X Y W H "Title" function
```

Where each of `X`, `Y`, `W`, `H` may be:

- an integer (absolute columns/rows)
- a percentage (e.g., `40%`), which is calculated based on the current terminal size.

Examples:

- Left column: `widget 2 2 40% 30% "Disk" disk_widget`
- Right column: `widget 42% 2 40% 30% "CPU" cpu_widget`
- Full width bottom: `widget 2 40% 80% 30% "Net" net_widget`

## AUTHOR

Nadim Khemir

