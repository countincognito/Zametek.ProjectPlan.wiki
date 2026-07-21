Projectplan.net is not intended as a project tracker. However, it does offer some basic tracking capability using the `Tracking` tab.

As with all other aspects of running a project, projectplan.net does not place activities at the centre of tracking. Instead it tries to keep things simple and more reflective of real life by measuring the level of progress achieved over time separately from the amount of effort expended over time.

The `Tracking` tab shows one day at a time, with controls along the bottom for moving between days. A `Sync to current date` button (the `↺` symbol) jumps straight to today, so you can record the latest progress without scrolling through the calendar.

## Resource Tracking

Resource tracking is used to measure the amount of effort expended over time. This is done by highlighting a particular day for a given resource and opening the multi-select drop-down. This drop-down has three columns:

1. A selectable checkbox to signify that the resource worked on a particular activity on that day
1. A percentage value to signify how much of the day the resource spent working on that activity
    1. **Note**: the total percentage effort across all activities for a given day is not restricted to 100% (a resource can be recorded as having worked more or less than a full day if that is accurate)
1. The activity ID
    1. **Note**: hovering over the ID value with the mouse pointer will reveal the activity name in the tooltip for easy reference

There is a fast navigation button for each resource row in the `Find` column, which will help you quickly find the most recent day for a particular resource that has a valid input value.

* `>>` means that the most recent day is later and to the right
* `<<` means that the most recent day is earlier and to the left
* `==` means that you are currently on the most recent day
* `-` means that no valid entries appear in the row

Please be aware that, if a resource is removed from a project, then all the corresponding tracking entries for that resources will be removed as well. As such, if historical tracking accuracy is important, then it is recommended to leave any old resources in the project in order to reflect the historical reality.

[![Sample resource tracking](assets/sample_tracking_resources.png)](assets/sample_tracking_resources.png)

## Activity Tracking

Activity tracking is used to measure the level of progress achieved over time. This is done by highlighting a particular day for a given activity and adding a percentage value for how complete that activity was on that day.

**Note**: the maximum level of progress possible for a given activity is 100%, and it is not necessary for any resource to have expended any effort on that activity for the progress to count (the two measurements are completely independent). It is also possible for the level of progress for a given activity to go down as well as up over time.

To save you hunting for the latest figure, the **most recent recorded progress** for each activity is shown as a small boxed percentage next to its name, so you can see at a glance how complete every activity currently is.

There is a fast navigation button for each activity row in the `Find` column, which will help you quickly find the most recent day for a particular activity that has a valid input value.

* `>>` means that the most recent day is later and to the right
* `<<` means that the most recent day is earlier and to the left
* `==` means that you are currently on the most recent day
* `-` means that no valid entries appear in the row

Please be aware that, if an activity is removed from a project, then all the corresponding tracking entries for that activity will be removed as well. Plus, all the corresponding tracking entries for that activity across all resources will be removed as well. As such, if historical tracking accuracy is important, then it is recommended to leave any old activities in the project in order to reflect the historical reality.

[![Sample activity tracking](assets/sample_tracking_activities.png)](assets/sample_tracking_activities.png)

For more details see:

* [[Gantt chart|Gantt-chart]]
* [[Earned-value analysis|Earned-value-analysis]]
