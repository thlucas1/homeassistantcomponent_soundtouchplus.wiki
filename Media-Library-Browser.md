Media Library Browsing support was extended with the 1.0.27 release version of the integration.  It now includes not only the stock My media, Text-To-Speech, and Camera libraries, but also adds SoundTouch specific media content: Pandora Stations, SoundTouch Presets, and SoundTouch Recently Played libraries.

The following library index node content is supported:

- [Pandora Stations](#pandora-stations)
- [SoundTouch Presets](#soundtouch-presets)
- [SoundTouch Recently Played](#soundtouch-recently-played)

### How it Looks
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/a976c5c4-ca35-4fdf-a512-54c57b000c8d)

### Requirements
Music Service accounts must be configured in the Bose SoundTouch App to access certain music services.  See the Requirements section in the individual services below for more details.  

Use the [Bose SoundTouch App](https://downloads.bose.com/ced/soundtouch/soundtouch_controller_app/index.html) to add / remove music service accounts to your SoundTouch device.

### Customized Icon
A custom icon (or logo) can be displayed for each library index item by adding the images to the `\config\www\images\` location with a filename format or `soundtouchplus_medialib_<NAME>.png`, where `<NAME>` is the index entry name.  For example, the "Pandora Stations" entry image file name would be `soundtouchplus_medialib_pandora_stations.png`.  The specified images will be displayed in the HA media browser index page.  A stock `playlist` image will be displayed if a custom image is not found for an index entry.


## Pandora Stations
This library node will display content from your [Pandora My Collection](https://www.pandora.com/collection) of personalized music library items and playlists.

### How it Looks
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/a015a440-ddb8-4cf3-b193-ce94652e427f)

### How it Works
The list of stations is queried via the SoundTouch device, and returned to the media browser for display.  Cover art images (if any) are in the form of url links, supplied by the Pandora music service.

### Requirements
A Pandora Music Service account must be configured in the [SoundTouch App](https://downloads.bose.com/ced/soundtouch/soundtouch_controller_app/index.html) and in good standing at the time the service is called; otherwise, the service will fail.  

### Customized Icon
A custom icon (or logo) can be displayed for this library index entry by adding the image to the `\config\www\images\` location with a filename of `soundtouchplus_medialib_pandora_stations.png`.  The specified image will be displayed in the HA media browser index page.  A stock `playlist` image will be displayed if a custom image is not found for an index entry.

Use the following image if you like (copyright Pandora, all rights reserved):  
![soundtouchplus_medialib_pandora_stations](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/4241cc00-961d-42b6-8dc5-43da89ef6d22)


## SoundTouch Presets
Displays the current SoundTouch preset list for a given device. 

This will allow you to select a preset item for play on the device by tapping on a preset image.  

### How it Looks
![soundtouchplus_no_image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/1a648cd0-f5ba-442f-98d5-c5a654df39b4)

### How it Works
The list of presets is queried from the SoundTouch device, and returned to the media browser for display.  Cover art images (if any) are in the form of url links, supplied by the music service for each item.

### Requirements
`Preset` items do not require a music service account in order to be listed; however, you must have a valid music service account configured and in good standing in order to PLAY content.  For example, if you have a defined preset that is a Spotify playlist, but have let your Spotify Premium subscription lapse, then the content cannot be played on the device.

### Customized Icon
A custom icon (or logo) can be displayed for this library index entry by adding the image to the `\config\www\images\` location with a filename of `soundtouchplus_medialib_presets.png`.  The specified image will be displayed in the HA media browser index page.  A stock `playlist` image will be displayed if a custom image is not found for an index entry.

Use the following image if you like:  
![soundtouchplus_medialib_presets](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/8a3b8701-9920-4afc-be21-32c963cf68ed)


## SoundTouch Recently Played
Displays the current SoundTouch recently played list for a given device. 

This will allow you to select a recently played item for play on the device by tapping on the selected content item.  

### How it Looks
![soundtouchplus_no_image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/1a648cd0-f5ba-442f-98d5-c5a654df39b4)

### How it Works
The list of recently played items is queried from the SoundTouch device, and returned to the media browser for display.  Cover art images (if any) are in the form of url links, supplied by the music service for each item.  Note that the SoundTouch device software will remove cover images (due to copyright limitations) for some music services (Spotify in particular).

### Requirements
`Recently Played` items do not require a music service account in order to be listed; however, you must have a valid music service account configured and in good standing in order to PLAY content.  For example, if you have a recently played item that is a Spotify playlist, but have let your Spotify Premium subscription lapse, then the content cannot be played on the device.

### Customized Icon
A custom icon (or logo) can be displayed for this library index entry by adding the image to the `\config\www\images\` location with a filename of `soundtouchplus_medialib_recently_played.png`.  The specified image will be displayed in the HA media browser index page.  A stock `playlist` image will be displayed if a custom image is not found for an index entry.

Use the following image if you like:  
![soundtouchplus_medialib_recently_played](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/a34e1df2-b1f0-4a58-ab70-d5da05009790)


