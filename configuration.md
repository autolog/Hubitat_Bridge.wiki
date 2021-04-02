The configuration of the Hubitat Bridge Plugin is very straightforward. 

Presently, all the plugin's configuration options are related to the levels 
of logging.

![Configuration Dialog](images/img_plugin_configuration_dialog_1.png)

The levels can be selected individually for the Indigo Event Log and the plugin log.

![Configuration Dialog](images/img_plugin_configuration_dialog_2.png)

The plugin log can be from the Indigo Event Log, click on **Show Event Log Folder** and then in the displayed Finder window, navigate to the 
**com.autologplugin.indigoplugin.hubitat** folder and view the **plugin.log** file.

If you select a log level of **MQTT Topic Logging Messages** then all messages received from MQTT will be logged.

As this can soon fill the log up and make it difficult to track down individual devices, you can filter the MQTT messages by selecting one or more
hubitat devices to log. You can do multiple selections by holding down the command key.

