Device configuration options can be accessed from the Home Assistant UI [SoundTouchPlus Integration Details](http://homeassistant:8123/config/integrations/integration/soundtouchplus) page; click the `CONFIGURE` button to access the options for each device.

Note that configuration options are device specific, so you will need to configure each device separately.

_Figure 1 - Home Assistant UI Integration Page__
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/1b59a5a3-9801-4d02-81b9-63b45b1af513)

# SoundTouchPlus Options Form

![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/35cd5165-55f9-44e4-a78e-b9166b0ea09e)


### Source List
This multi-select listbox manage sources that will be displayed in the user-interface for media players that support source selection.  Check all source that you would like to display in the list.  

For sources that require a station or location (e.g. PANDORA, SPOTIFY, TUNEIN, etc), a lookup is performed on the recent stations activity to retrieve the last station that was played on that source. Note that the source WILL NOT BE SWITCHED if there are no recently played items for that source.

_Figure 2 - Source List Selection_
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/cadf7508-f0c7-42d5-bd9c-dba891229bbc)

