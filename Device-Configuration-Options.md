Device configuration options can be accessed from the Home Assistant UI [SoundTouchPlus Integration Details](http://homeassistant:8123/config/integrations/integration/soundtouchplus) page (see Figure 1).  

_Figure 1 - Home Assistant UI Integration Page_  
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/1b59a5a3-9801-4d02-81b9-63b45b1af513)

Click the `ADD DEVICE` button to manually add a new SoundTouch device using the [Add Device Form](#add-device-form).

Click the `CONFIGURE` button to access the [Device Options Form](#device-options-form) for each device.  

Configuration options are device specific, so you will need to add / configure each device separately.


# Add Device Form
The SoundTouchPlus Add Device Form (Figure 2) allows you to configure a new SoundTouch device.  All fields are required; adjust the settings to your taste.  Click the `Submit` button once you are finished to submit your changes, or the `X` button at the top right to cancel without saving.

_Figure 2 - Add Device Form_  
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/3e6ccaa9-0a0b-4fa2-b8ac-9298367e1aa3)

The following fields are available for this form:

### IP Address
Enter the IPv4 Address of the SoundTouch device, which can be either a "decimal dot" address format (e.g. 192.168.1.130, etc) or a dns alias (e.g. "bosesoundbarbedroom.mynetwork.com").

It is recommended that you assign static IP addresses to all of your SoundTouch devices prior to adding them to the integration.  This avoids the issue of a changing IP address, which will force you to reconfigure the device again when your routers' DHCP server assigns it a different address.  Static IP address assignment is usually done in your router settings, and involves knowing the IP address that you want to assign as well as the MAC address of the SoundTouch device.  Consult your router documentation for more details on how to assign a static IP address.

### Port
Enter the port number that the SoundTouch WebServices API server listens on for requests.  This is normally hard-coded by the manufacturer, and is usually 8090.

### WebSocket Port
Enter the port number that the SoundTouch WebSocket API server uses to communicate device status to interested parties.  This is hard-coded by the manufacturer, and is usually 8080.  You can also specify a value of zero (0) to disable websocket support.  

Enabling websocket support (with a value of 8080) is more efficient, as the device will send status updates to the integration when something changes (e.g. volume level, now playing media content status, preset updates, and many more).  

Disabling websocket support (with a value of 0) is inefficient, as it causes the integration to manually poll the device every 10 seconds for ALL status updates.  

### WebSocket Ping Interval
Enter the ping interval (in seconds) used to keep the websocket connection alive, or a value of zero to disable ping intervals.  If enabled (e.g. not zero), the value must be in the range of 30 (seconds) to 3600 (60 minutes).  It is recommended that you disable websocket pings, unless you have network issues that require it.


# Device Options Form
The SoundTouchPlus Device Options Form (Figure 3) allows you to customize various aspects of the integration.  Adjust the settings to your taste.  Click the `Save` button once you are finished to save your changes, or the `X` button at the top right to cancel without saving.

_Figure 3 - SoundTouchPlus Device Options Form_  
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/35cd5165-55f9-44e4-a78e-b9166b0ea09e)

The following fields are available for this form:

### Source List Selections
This multi-select listbox manages the source list that will be displayed in the HA UI for media players that support source selection.  Check all sources that you would like to display in the list.  

If no selections are made, then ALL available sources will be displayed by default.

A note about source selection from the media player UI ... for sources that require a station or location (e.g. PANDORA, SPOTIFY, TUNEIN, etc), a lookup is performed on the recent stations activity to retrieve the last station that was played on that source. Note that the source WILL NOT BE SWITCHED if there are no recently played items for that source.  Regarding source that do not require a station or location (e.g. BLUETOOTH, AUX, etc), the source is switched immediately.

_Figure 3 - Source List Selection_  
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/cadf7508-f0c7-42d5-bd9c-dba891229bbc)
