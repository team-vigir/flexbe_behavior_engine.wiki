* Make sure you have _rosbridge_ installed:

        sudo apt-get install ros-indigo-rosbridge-server

* Install the _FlexBE Chrome App_:
    * Open your Chrome or Chromium browser and navigate to the extensions page (`chrome://extensions/`)
    * Drop the provided `FlexBE.crx` [file](https://github.com/team-vigir/flexbe_behavior_engine/blob/master/FlexBE.crx) onto the extensions page and confirm installation

The _FlexBE Chrome App_ will be launched by a usual ROS launch file like any other user interface and will not require you to open your browser. However, when you have Chrome, Chromium, or another instance of the App open when running , Chrome fails for some reason to close the App when you Ctrl+C.

When you use the app for the first time, you need to configure your working environment.
Navigate to the _Configuration_ view
and set the workspace references in the _Workspace_ panel:
* `Behaviors folder` should point
to the folder where you want to store all ROS packages implementing behaviors
* `flexbe_behaviors folder` should point
to your newly created `flexbe_behaviors` or equivalent ROS package

Furthermore, add folders to the state library of the editor
by clicking _Add Folder_ in the panel _State Library_.
You may want to add at least the folder inside the _flexbe_states_ package
containing all the generic states.
Make sure to add the folder which contains the states, not the ROS package itself (i.e. `... /flexbe_states/src/flexbe_states`).

[Back to Tutorials](/team-vigir/flexbe_behavior_engine/wiki/Tutorials)