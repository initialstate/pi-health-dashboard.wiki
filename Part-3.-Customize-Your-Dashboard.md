![Initial Dashboard](https://github.com/InitialState/pi-health-dashboard/wiki/img/dashboard_initial.png)

Go to your Initial State account and click on the new data bucket called :computer: Pi3 Performance then click on Tiles to view the dashboard. Your initial dashboard will look similar to the one above after your pihealth.py script has run for a few minutes. Let's customize and organize the data on this dashboard into something useful.

![Initial Dashboard](https://github.com/InitialState/pi-health-dashboard/wiki/img/dashboard_create1.gif)

There are a lot of tiles and data streams in this dashboard. Let's make the tiles smaller and get all of the information onto a single screen. Click on the Edit Tiles button in the top left corner and deselect "Always Fit Tiles". This puts our dashboard layout into manual mode. Next, resize each tile to 1/4 its original size by click+dragging the corner of each tile while in edit mode. You can drag each tile to whatever position you like on the screen. I created three groups of tiles, one for CPU usage, one for disk/memory usage, and one for network usage (see below). 

![Initial Dashboard](https://github.com/InitialState/pi-health-dashboard/wiki/img/dashboard_create2.gif)

One of the many nifty things you can do with this dashboard is create multiple tiles / data views per data stream. For example, you can create tiles to see the line graph for CPU Temperature as well as a gauge graph and the last value. To add a new tile, click on Edit Tiles, then +Add Tile. The new tiles configuration box will popup. Select the data stream that will drive this tile in the SignalKey box, then choose the Tile Type, and create a title for this tile. 

In my dashboard, I created multiple views for CPU Temperature, CPU Usage, and each individual CPU Usage data stream. 

![Initial Dashboard](https://github.com/InitialState/pi-health-dashboard/wiki/img/dashboard_create3.gif)

You can change the view type of tile type by right-clicking on a tile and selecting Configure Tile to bring up the Tile Configuration dialog box. Select the desired Tile Type in the drop-down menu.

![Initial Dashboard](https://github.com/InitialState/pi-health-dashboard/wiki/img/dashboard_create4.gif)

The gauge graph is extremely useful for data streams such as Disk Usage(%) and CPU Usage(%). When you select a gauge graph view, you can set the min and max value for the gauge in the Tile Configuration. It is important to set the min/max to 0/100 for Disk Usage(%) and CPU Usage(%) gauges to make sense. 

![Initial Dashboard](https://github.com/InitialState/pi-health-dashboard/wiki/img/dashboard_final.png)

This is what my dashboard looks like after I finished customizing it. This dashboard is publicly shared for you to play with [here] (https://app.initialstate.com/#/tiles/3fde0e14-aa79-46eb-9a5e-a63c0150d53e). I can get a ton of information-at-a-glance such as disk usage, memory usage, spikes in CPU usages, CPU temperature changes, etc. 

![Initial Dashboard](https://github.com/InitialState/pi-health-dashboard/wiki/img/dashboard_final.gif)

Tiles gives you several options to mine through your data such as the [timeline](http://support.initialstate.com/knowledgebase/articles/716787-tiles-timeline), [comparing two time periods](http://support.initialstate.com/knowledgebase/articles/780828-tiles-comparing-two-time-periods), [multiple signals in one tile](http://support.initialstate.com/knowledgebase/articles/871257-tiles-view-multiple-signals-in-one-tile), and [more](http://support.initialstate.com/knowledgebase/topics/102613-tiles). You can even [view your dashboard on your mobile device](http://support.initialstate.com/knowledgebase/articles/785268-tiles-mobile-support) and [add an app icon to your home screen](http://support.initialstate.com/knowledgebase/articles/785265-mobile-add-icon-to-ios-home-screen).

[<< Part 2: psutil](Part-2.-psutil)