The following dashboards are useful to me in my environment, so I thought I would post them here in case anyone else finds them useful.

## Preset List
Displays the current SoundTouch preset list for a given device. 

This will allow you to select a preset item for play on the device by tapping on a preset image.  

It will also allow you to SET a preset slot to the currently playing content item by tapping and holding on a preset image.  If the slot is empty, then it will be filled.  If the slot is not empty, then it will be overwritten.  Your SoundTouch device will also beep, indicating that a preset was stored.

### How it Looks
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/3e40d1c4-8e53-4e4a-ba69-cda0e3f1cd61)

### How it Works
A template trigger is defined (via `configuration.yaml`) that will fire when the integration updates its `soundtouchplus_presets_lastupdated` attribute (e.g. an epoch datetime value).  The integration updates this attribute whenever the [preset_list](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/Services-Provided#get-preset-list) service is called directly, or when a `presetsupdated` websocket event is received from the SoundTouch device.  The websocket event can occur from a variety of ways: by the SoundTouch App when a preset is updated; by the 'press and hold' of a preset button on the phsyical device; or by the Python 3 [BoseSoundTouchApi](https://github.com/thlucas1/bosesoundtouchapi?tab=readme-ov-file#bose-soundtouch-api-python3-library) methods ([StorePreset](https://bosesoundtouchapi.readthedocs.io/en/latest/bosesoundtouchapi/soundtouchclient.html#SoundTouchClient.StorePreset), [RemovePreset](https://bosesoundtouchapi.readthedocs.io/en/latest/bosesoundtouchapi/soundtouchclient.html#SoundTouchClient.RemovePreset)).

The template trigger action calls the integrations' [preset_list](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/Services-Provided#get-preset-list) service to retrieve the current list of defined presets on the device.  The preset list is returned as service response data, which gets stored to a variable named `service_response`.

The template trigger sensor step updates the `sensor.soundtouchplus_list_presets` template sensor state to the same value as the `soundtouchplus_presets_lastupdated` attribute.  It also sets the `sensor.soundtouchplus_list_presets` template sensor `serviceResponse` attribute with the preset list data.

The template sensor can then be referenced in Lovelace UI cards that support templates.

### Requirements
The following are required in order to use this dashboard:
- [HASS-Browser_Mod 2 Custom Card](https://github.com/thomasloven/hass-browser_mod?tab=readme-ov-file#browser_mod-2) is used to display the list.  Install it via HACS using the [Install Instructions](https://github.com/thomasloven/hass-browser_mod?tab=readme-ov-file#installation-instructions) page.
- `soundtouchplus_no_image.png` image to show for items that do not contain cover artwork.
- `configuration.yaml` trigger definitions (see below).
- `input_boolean.always_enabled_helper` must be defined as an 'always on' toggle switch.  This is defined in the [HA Configuration Helpers](http://homeassistantvm:8123/config/helpers) page as a toggle switch named `always_enabled_helper`.  Once it is defined set it to `On` and leave it on.

### configuration.yaml Changes
The following must be added to your `configuration.yaml` (or equivalent `template` definitions file).  It is a trigger that detects when the preset list changes on the device, and updates a template sensor attribute with the updated list.  The `HASS-Browser_Mod Custom Card` detects the change, and updates the dashboard.

You will need to make the following changes to the yaml:
- change `media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID` to your SoundTouch device entity_id (e.g. `media_player.familyroom_soundbar`)

```
# SoundTouchPlus Preset List Update Template Sensor.
# Triggered when the 'soundtouchplus_presets_lastupdated' state changes (or when HA starts).
# IMPORTANT - Always set the sensor name and unique_id to match
  - trigger:
      - platform: state
        entity_id:
          - media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID 
        attribute: soundtouchplus_presets_lastupdated
      - platform: homeassistant
        event: start
    action:
      - service: system_log.write
        data:
          level: info
          logger: my_templates_automation
          message: "Automation triggered: SoundTouchPlus Preset List Update Trigger"
      - service: soundtouchplus.preset_list
        data:
          entity_id: media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID
          include_empty_slots: true
        response_variable: service_response
    sensor:
      - name: soundtouchplus_list_presets
        unique_id: soundtouchplus_list_presets
        state: "{{ now().strftime('%Y-%m-%d %H:%M:%S') }}"
        attributes:
          serviceResponse: "{{ service_response }}"
```

### Lovelace UI Card Definition
Add the following YAML to a dashboard of your choice.  

I chose a View Type of `Masonry (default)` for my preset dashboard, so it is centered in the viewport.  

This will dynamically build and format the content list into a grid with cover artwork and titles.  It also supports tap actions on the grid items.  

You will need to make the following changes to the yaml:
- change `media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID` to your SoundTouch device entity_id (e.g. `media_player.familyroom_soundbar`)

```
type: vertical-stack
cards:
  - type: markdown
    content: |-
      # Bose SoundTouch Preset List
      Tap an item to play the content.
      Tap and hold an item to store now playing media as preset.
      Last refreshed on: {{ states('sensor.soundtouchplus_list_presets') }}
  - type: custom:auto-entities
    card:
      type: grid
      columns: 3
    card_param: cards
    filter:
      template: >-

        {% set serviceResponse = None -%} 

        {%- set itmMediaPlayerEntityId = 'media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID' -%}

        {%- if has_value('sensor.soundtouchplus_list_presets') -%}

        {%-   set serviceResponse = state_attr('sensor.soundtouchplus_list_presets','serviceResponse') -%}

        {%- endif -%}

        {%- if serviceResponse != None -%}

          {%- for preset in serviceResponse['presets']['preset'] -%}
          
            {%- set itmId = preset['@id'] | default(0) -%}
            {%- set itmSourceTitle = preset['@SourceTitle'] | default('') -%}
            {%- set itmContainerArt = preset['ContentItem']['containerArt'] | default('/local/images/soundtouchplus_no_image.png') -%}
            {%- set itmItemName = preset['ContentItem']['itemName'] | default('') -%}
            {%- set itmSource = preset['ContentItem']['@source'] | default('') -%}
            {%- set itmSourceAccount = preset['ContentItem']['@sourceAccount'] | default('') -%}
            {%- set itmItemType = preset['ContentItem']['@type'] | default('') -%}
            {%- set itmLocation = preset['ContentItem']['@location'] | default('') -%}
            {%- set itmIsPresetable = preset['ContentItem']['@isPresetable'] | default('false') -%}
            {%- if itmItemName != 'empty preset' -%}
            {{
              {
        'type': 'picture-entity',    
        'entity': 'input_boolean.always_enabled_helper',  
        'image': itmContainerArt,  
        'show_state': false,    
        'show_name': true,    
        'name': itmItemName,  
        'tap_action': {
          'action': 'fire-dom-event',
          'browser_mod': {
            'browser_id': 'THIS',
            'service': 'soundtouchplus.play_contentitem', 
            'data': { 
              'entity_id': itmMediaPlayerEntityId,
              'name': itmItemName,
              'source': itmSource,
              'source_account': itmSourceAccount,
              'item_type': itmItemType,
              'location': itmLocation,
              'container_art': itmContainerArt,
              'is_presetable': itmIsPresetable
                    }
                  } 
                },
        'hold_action': {
          'action': 'fire-dom-event',
          'browser_mod': {
            'browser_id': 'THIS',
            'service': 'soundtouchplus.remote_keypress', 
            'data': { 
              'entity_id': itmMediaPlayerEntityId,
              'key_id': 'PRESET_' + itmId,
              'key_state': 'press'
                    }
                  } 
                }
              }
            }},
            {%- else -%}
            {{
              {
        'type': 'picture-entity',    
        'entity': 'input_boolean.always_enabled_helper',  
        'image': '/local/images/soundtouchplus_no_image.png',    
        'show_state': false,  
        'show_name': true,    
        'name': itmItemName,    
        'tap_action': {
          'action': 'fire-dom-event',
          'browser_mod': {
            'browser_id': 'THIS',
            'service': 'soundtouchplus.remote_keypress', 
            'data': { 
              'entity_id': itmMediaPlayerEntityId,
              'key_id': 'PRESET_' + itmId,
              'key_state': 'press'
                    }
                  } 
                }
              }
            }},
            {%- endif -%}
          {%- endfor -%}
        {%- endif -%}
```

### No Image File
Save the following to the `\config\www\images\soundtouchplus_no_image.png` location.  This image will be displayed for grid items that do not have cover art assigned or are an empty preset slot.  
![soundtouchplus_no_image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/1a648cd0-f5ba-442f-98d5-c5a654df39b4)


## Music Service - Pandora List
Displays your collection of Pandora Music Service station favorites.

This will allow you to select a station item for play on the device by tapping on an item image.  

### How it Looks
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/2ea05899-9797-4e7a-839a-3885b3b7decf)

### How it Works
A template trigger is defined (via `configuration.yaml`) that will fire every 2 hours to update the list.

The template trigger action calls the integrations' [musicservice_station_list](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/Services-Provided#get-music-station-list) service to retrieve the current list of stations.  The list is returned as service response data, which gets stored to a variable named `service_response`.

The template trigger sensor step updates the `sensor.soundtouchplus_list_musicservice_pandora` template sensor state to the current datetime.  It also sets the `sensor.soundtouchplus_list_musicservice_pandora` template sensor `serviceResponse` attribute with the list data.

The template sensor can then be referenced in Lovelace UI cards that support templates.

### Requirements
The following are required in order to use this dashboard:
- [HASS-Browser_Mod 2 Custom Card](https://github.com/thomasloven/hass-browser_mod?tab=readme-ov-file#browser_mod-2) is used to display the list.  Install it via HACS using the [Install Instructions](https://github.com/thomasloven/hass-browser_mod?tab=readme-ov-file#installation-instructions) page.
- `soundtouchplus_no_image.png` image to show for items that do not contain cover artwork.
- `configuration.yaml` trigger definitions (see below).
- `input_boolean.always_enabled_helper` must be defined as an 'always on' toggle switch.  This is defined in the [HA Configuration Helpers](http://homeassistantvm:8123/config/helpers) page as a toggle switch named `always_enabled_helper`.  Once it is defined set it to `On` and leave it on.

### configuration.yaml Changes
The following must be added to your `configuration.yaml` (or equivalent `template` definitions file).  It is a trigger that fires every 2 hours to update a template sensor with the music service list.  The `HASS-Browser_Mod Custom Card` detects the change, and updates the dashboard.

You will need to make the following changes to the yaml:
- change `media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID` to your SoundTouch device entity_id (e.g. `media_player.familyroom_soundbar`)
- change `YOUR_PANDORA_USERID` to your Pandora source account id; this is usually the email address that is used to login to Pandora.
```
# SoundTouchPlus Music Service Pandora Station List Update Trigger.
# Triggered every 4 hours (or when HA starts) to refresh Pandora Music Service station favorites.
# IMPORTANT - Always set the sensor name and unique_id to match in the sensor step.
  - trigger:
      - platform: time_pattern
        hours: "/4"
      - platform: homeassistant
        event: start
    action:
      - service: system_log.write
        data:
          level: info
          logger: my_templates_automation
          message: "Automation triggered: SoundTouchPlus Music Service Pandora Station List Update Trigger"
      - service: soundtouchplus.musicservice_station_list
        data:
          entity_id: media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID
          source: PANDORA
          source_account: YOUR_PANDORA_USERID
          sort_type: dateCreated
        response_variable: service_response
    sensor:
      - name: soundtouchplus_list_musicservice_pandora
        unique_id: soundtouchplus_list_musicservice_pandora
        state: "{{ now().strftime('%Y-%m-%d %H:%M:%S') }}"
        attributes:
          serviceResponse: "{{ service_response }}"
```

### Lovelace UI Card Definition
Add the following YAML to a dashboard of your choice.  I chose a View Type of `Panel (1 card)` for my dashboard, so it covers the entire width of the viewport.  

This will dynamically build and format the content list into a grid with cover artwork and titles.  It also supports tap actions on the grid items.  

You will need to make the following changes to the yaml:
- change `media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID` to your SoundTouch device entity_id (e.g. `media_player.familyroom_soundbar`)

```
type: vertical-stack
cards:
  - type: markdown
    content: |-
      # Bose SoundTouch Pandora Stations
      Tap an item to play the content.
      Last refreshed on: {{ states('sensor.soundtouchplus_list_musicservice_pandora') }}
  - type: custom:auto-entities
    card:
      type: grid
      columns: 8
    card_param: cards
    filter:
      template: >-
    
        {% set serviceResponse = None -%} 
    
        {%- set itmMediaPlayerEntityId = 'media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID' -%}
    
        {%- if has_value('sensor.soundtouchplus_list_musicservice_pandora') -%}
    
        {%-   set serviceResponse = state_attr('sensor.soundtouchplus_list_musicservice_pandora','serviceResponse') -%}
    
        {%- endif -%}
    
        {%- if serviceResponse != None -%}
    
          {%- for item in serviceResponse['items']['item'] -%}

            {%- set itmSourceTitle = item['@SourceTitle'] | default('') -%}
            {%- set itmContainerArt = item['ContentItem']['containerArt'] | default('/local/images/soundtouchplus_no_image.png') -%}
            {%- set itmItemName = item['ContentItem']['itemName'] | default('') -%}
            {%- set itmSource = item['ContentItem']['@source'] | default('') -%}
            {%- set itmSourceAccount = item['ContentItem']['@sourceAccount'] | default('') -%}
            {%- set itmLocation = item['ContentItem']['@location'] | default('') -%}
            {%- set itmIsPresetable = item['ContentItem']['@isPresetable'] | default('') -%}
            {{
              {
        'type': 'picture-entity',   
        'entity': 'input_boolean.always_enabled_helper',
        'image': itmContainerArt,   
        'show_state': false,   
        'show_name': true,  
        'name': itmItemName,   
        'tap_action': {
          'action': 'fire-dom-event',
          'browser_mod': {
            'browser_id': 'THIS',
            'service': 'soundtouchplus.play_contentitem', 
            'data': { 
              'entity_id': itmMediaPlayerEntityId,
              'name': itmItemName,
              'source': itmSource,
              'source_account': itmSourceAccount,
              'location': itmLocation,
              'container_art': itmContainerArt,
              'is_presetable': itmIsPresetable
                    }
                  } 
                }
              }
            }},
          {%- endfor -%}
        {%- endif -%}
```

### No Image File
Save the following to the `\config\www\images\soundtouchplus_no_image.png` location.  This image will be displayed for grid items that do not have cover art assigned.  
![soundtouchplus_no_image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/1a648cd0-f5ba-442f-98d5-c5a654df39b4)


## Recently Played List
Displays the recently played content list for a given device.  

This will allow you to select a preset item for play on the device by tapping on a preset image.  

### How it Looks
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/c5f5993b-82f3-464c-99ab-e43bc58c9d59)

### How it Works
A template trigger is defined (via `configuration.yaml`) that will fire when the integration updates its `soundtouchplus_recents_lastupdated` attribute (e.g. an epoch datetime value).  The integration updates this attribute whenever the [recent_list](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/Services-Provided#get-recent-list) service is called directly, or when a `recentsupdated` websocket event is received from the SoundTouch device.  The websocket event can occur from a variety of ways: by the SoundTouch App when new content is played; by the press of a preset button on the phsyical device; or by the Python 3 [BoseSoundTouchApi](https://github.com/thlucas1/bosesoundtouchapi?tab=readme-ov-file#bose-soundtouch-api-python3-library) play content methods ([PlayContentItem](https://bosesoundtouchapi.readthedocs.io/en/latest/bosesoundtouchapi/soundtouchclient.html#SoundTouchClient.PlayContentItem), [SelectPreset](https://bosesoundtouchapi.readthedocs.io/en/latest/bosesoundtouchapi/soundtouchclient.html#SoundTouchClient.SelectPreset), etc).

The template trigger action calls the integrations' [recent_list](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/Services-Provided#get-recent-list) service to retrieve the current list of recently played content on the device.  The recent list is returned as service response data, which gets stored to a variable named `service_response`.

The template trigger sensor step updates the `sensor.soundtouchplus_list_recents` template sensor state to the same value as the `soundtouchplus_recents_lastupdated` attribute.  It also sets the `sensor.soundtouchplus_list_recents` template sensor `serviceResponse` attribute with the recent list data.

The template sensor can then be referenced in Lovelace UI cards that support templates.

### Requirements
The following are required in order to use this dashboard:
- [HASS-Browser_Mod 2 Custom Card](https://github.com/thomasloven/hass-browser_mod?tab=readme-ov-file#browser_mod-2) is used to display the list.  Install it via HACS using the [Install Instructions](https://github.com/thomasloven/hass-browser_mod?tab=readme-ov-file#installation-instructions) page.
- `soundtouchplus_no_image.png` image to show for items that do not contain cover artwork.
- `configuration.yaml` trigger definitions (see below).
- `input_boolean.always_enabled_helper` must be defined as an 'always on' toggle switch.  This is defined in the [HA Configuration Helpers](http://homeassistantvm:8123/config/helpers) page as a toggle switch named `always_enabled_helper`.  Once it is defined set it to `On` and leave it on.

### configuration.yaml Changes
The following must be added to your `configuration.yaml` (or equivalent `template` definitions file).  It is a trigger that detects when the recent list changes on the device, and updates a template sensor with the updated list.  The `HASS-Browser_Mod Custom Card` detects the change, and updates the dashboard.

You will need to make the following changes to the yaml:
- change `media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID` to your SoundTouch device entity_id (e.g. `media_player.familyroom_soundbar`)

```
# SoundTouchPlus Recent Station List Update Template Sensor.
# Triggered when the 'soundtouchplus_recents_lastupdated' state changes (or when HA starts).
# IMPORTANT - Always set the sensor name and unique_id to match
  - trigger:
      - platform: state
        entity_id:
          - media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID 
        attribute: soundtouchplus_recents_lastupdated
      - platform: homeassistant
        event: start
    action:
      - service: system_log.write
        data:
          level: info
          logger: my_templates_automation
          message: "Automation triggered: SoundTouchPlus Recent List Update Trigger"
      - service: soundtouchplus.recent_list
        data:
          entity_id: media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID
        response_variable: service_response
    sensor:
      - name: soundtouchplus_list_recents
        unique_id: soundtouchplus_list_recents
        state: "{{ now().strftime('%Y-%m-%d %H:%M:%S') }}"
        attributes:
          serviceResponse: "{{ service_response }}"
```

### Lovelace UI Card Definition
Add the following YAML to a dashboard of your choice.  I chose a View Type of `Panel (1 card)` for my recently played dashboard, so it covers the entire width of the viewport.  

This will dynamically build and format the content list into a grid with cover artwork and titles.  It also supports tap actions on the grid items.  

You will need to make the following changes to the yaml:
- change `media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID` to your SoundTouch device entity_id (e.g. `media_player.familyroom_soundbar`)

```
type: vertical-stack
cards:
  - type: markdown
    content: |-
      # Bose SoundTouch Recent List
      Tap an item to play the content.
      Last refreshed on: {{ states('sensor.soundtouchplus_list_recents') }}
  - type: custom:auto-entities
    card:
      type: grid
      columns: 8
    card_param: cards
    filter:
      template: >-
    
        {% set serviceResponse = None -%} 
    
        {%- set itmMediaPlayerEntityId = 'media_player.YOUR_SOUNDTOUCH_DEVICE_ENTITY_ID' -%}
    
        {%- if has_value('sensor.soundtouchplus_list_recents') -%}
    
        {%-   set serviceResponse = state_attr('sensor.soundtouchplus_list_recents','serviceResponse') -%}
    
        {%- endif -%}
    
        {%- if serviceResponse != None -%}
    
          {%- for recent in serviceResponse['recents']['recent'] -%}
          
            {%- set itmId = recent['@id'] | default(0) -%}
            {%- set itmSourceTitle = recent['@SourceTitle'] | default('') -%}
            {%- set itmContainerArt = recent['ContentItem']['containerArt'] | default('/local/images/soundtouchplus_no_image.png') -%}
            {%- set itmItemName = recent['ContentItem']['itemName'] | default('') -%}
            {%- set itmSource = recent['ContentItem']['@source'] | default('') -%}
            {%- set itmSourceAccount = recent['ContentItem']['@sourceAccount'] | default('') -%}
            {%- set itmItemType = recent['ContentItem']['@type'] | default('') -%}
            {%- set itmLocation = recent['ContentItem']['@location'] | default('') -%}
            {%- set itmIsPresetable = recent['ContentItem']['@isPresetable'] | default('') -%}
            {{
              {
        'type': 'picture-entity',   
        'entity': 'input_boolean.always_enabled_helper',
        'image': itmContainerArt,   
        'show_state': false,   
        'show_name': true,  
        'name': itmItemName,   
        'tap_action': {
          'action': 'fire-dom-event',
          'browser_mod': {
            'browser_id': 'THIS',
            'service': 'soundtouchplus.play_contentitem', 
            'data': { 
              'entity_id': itmMediaPlayerEntityId,
              'name': itmItemName,
              'source': itmSource,
              'source_account': itmSourceAccount,
              'item_type': itmItemType,
              'location': itmLocation,
              'container_art': itmContainerArt,
              'is_presetable': itmIsPresetable
                    }
                  } 
                }
              }
            }},
          {%- endfor -%}
        {%- endif -%}
```

Or if you prefer a button type of look without cover art images, replace the `picture-entity` base variables with the following (thanks [@jasebob](https://community.home-assistant.io/u/jasebob) for the tip):
```
...
        'type': 'button',
        'entity': 'input_boolean.always_enabled_helper',
        'show_state': false, 
        'show_icon': false,
        'show_name': true,
        'name': itmItemName,
...        
```

### No Image File
Save the following to the `\config\www\images\soundtouchplus_no_image.png` location.  This image will be displayed for grid items that do not have cover art assigned.  
![soundtouchplus_no_image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/1a648cd0-f5ba-442f-98d5-c5a654df39b4)
