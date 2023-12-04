The following enhancements were made to built-in services that are supported by the HA Media Player platform.

## `select_source` Enhancements

The `select_source` service call was extended to support the following source selection types:
1) select only a named source (e.g. standard behavior for backward compatibility).  
Your service call would look like this:  
    ```
    service: media_player.select_source
    data:
      source: AUX
    target:
      entity_id: media_player.soundtouch_10
    ```

2) select a named source with a sourceAccount value.  
This is required functionality for specific Bose SoundTouch devices (e.g. ST-300) that require you to supply a `sourceAcccount` value when switching the source.  For example, for selecting a `PRODUCT:TV` source, or selecting a PANDORA source with a user-id sourceAccount value.  
Your service call would look like this:  
    ```
    service: media_player.select_source
    data:
      source: PRODUCT:TV
    target:
      entity_id: media_player.soundtouch_300
    ```
    or for PANDORA:
    ```
    service: media_player.select_source
    data:
      source: PANDORA:MyPandoraUserId
    target:
      entity_id: media_player.soundtouch_300
    ```

3) specify `LOCAL` to call the SoundTouch `SelectLocalSource` service.  
This is required functionality for specific Bose SoundTouch devices that utilize a `LOCAL` source.  Note that the `LOCAL` source does not show up in the list of sources provided by the device (via the `/sources` service).  The integration will issue a call to the `/selectLocalService` service via the SoundTouch webservices api to select the proper source.  
Your service call would look like this:  
    ```
    service: media_player.select_source
    data:
      source: LOCAL
    target:
      entity_id: media_player.soundtouch_300
    ```

4) specify `LASTSOURCE` to call the SoundTouch `SelectLastSource` service.  
This allows you to select the previous source that was selected prior to the currently selected source.  The integration will issue a call to the `/selectLastSource` service via the SoundTouch webservices api to select the proper source.  
Your service call would look like this:  
    ```
    service: media_player.select_source
    data:
      source: LASTSOURCE
    target:
      entity_id: media_player.soundtouch_300
    ```

5) specify `LASTSOUNDTOUCHSOURCE` to call the SoundTouch `SelectLastSoundTouchSource` service.  
This allows you to select the previous SoundTouch source that was selected prior to the currently selected source.  The integration will issue a call to the `/selectLastSoundTouchSource` service via the SoundTouch webservices api to select the proper source.  
Your service call would look like this:  
    ```
    service: media_player.select_source
    data:
      source: LASTSOUNDTOUCHSOURCE
    target:
      entity_id: media_player.soundtouch_300
    ```


## `select_source` Enhancements


![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/1ea57453-2f3d-4430-82ee-4b7fd53cef4d)
