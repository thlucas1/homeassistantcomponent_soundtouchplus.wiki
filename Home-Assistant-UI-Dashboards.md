The following dashboards are useful to me in my environment, so I thought I would post them here in case anyone else finds them useful.

# Preset List
Displays the current SoundTouch preset list for a given device.  

The list is automatically syncronized (if websockets are enabled) if presets are updated by applications outside of Home Assistant (e.g. SoundTouch App, Press / Hold of a preset button on the device, via the Python 3 BoseSoundTouchApi, etc).  

#### Limitations
There is currently no tap-action support to select the preset for play.  I am still researching ways to accomplish that - stay tuned.

#### Screenshot Examples:
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/263ae624-9f89-4773-87b0-4730109a2538)

#### Requirements
The following are required in order to use this dashboard:
- [Lovelace HTML Jinja2 Template Card](https://github.com/PiotrMachowski/Home-Assistant-Lovelace-HTML-Jinja2-Template-card) is used to display the list.
- `configuration.yaml` trigger definitions (see below).

#### YAML - configuration.yaml
The following must be added to your `configuration.yaml` (or equivalent `template` definitions file).  It is a trigger that detects when the preset list changes on the device, and updates a sensor attribute with the updated list.  The `Lovelace HTML Jinja2 Template Card` detects the change, and updates the dashboard.

You will need to change the `media_player.your_soundtouch_device_entity_id` below to your main SoundTouch device entity_id.
```
# Bose Preset List Update Trigger.
# This trigger will fire when the `soundtouchplus_presets_lastupdated`
# attribute is changed by the soundtouchplus integration.
# Detects when the Bose Preset List changes by triggering on the
# `media_player., and updates the 
# 'sensor.bose_preset_list' sensor's `serviceResponse' attribute 
# with the service response data.
# IMPORTANT - Always set the sensor name and unique_id to match
template:
  - trigger:
      - platform: state
        entity_id:
          - media_player.your_soundtouch_device_entity_id  # <- change entity_id 
        attribute: soundtouchplus_presets_lastupdated
    action:
      - service: soundtouchplus.preset_list
        data:
          entity_id: "{{ trigger.entity_id }}"
        response_variable: service_response
    sensor:
      - name: bose_preset_list
        unique_id: bose_preset_list
        state: "{{ state_attr(trigger.entity_id, 'soundtouchplus_presets_lastupdated') }}"
        attributes:
          serviceResponse: "{{ service_response }}"
```

#### YAML - Lovelace UI Card
Add the following YAML (without modifications) to a dashboard of your choice.
```
type: custom:html-template-card
title: Bose SoundTouch Preset List
ignore_line_breaks: true
always_update: false
content: >
  {% set serviceResponse = None %} 

  {% if has_value('sensor.bose_preset_list'): %}

  {%   set serviceResponse = state_attr('sensor.bose_preset_list','serviceResponse') %}

  {% endif %} 

  {% if serviceResponse == None: %}  
    <div>Preset list is empty</div>
  {% else: %} 

  <style>
    table, td {
        border: none;
        padding: none;
        margin: none;
        text-align: left;
    }  
    .colName {
        display: normal;
        text-align: left;
        vertical-align: middle;
        font-size: larger;
    }
    .colSource {
        display: normal;
        text-align: left;
        vertical-align: middle;
        font-size: xx-small;
    }
    .colHide { 
        display:none;
    }  
    .colWide { 
        padding-left: 6px;
        width: 90%;
    }  
  </style> 

  <table class="colWide">
    <thead class="colHide">
      <tr>
        <th>containerArt</th>
        <th>itemName</th>
        <th>@source</th>
        <th>@id</th>
        <th>@type</th>
        <th>@location</th>
        <th>@sourceAccount</th>
      </tr>
    </thead>
    <tbody>{% for preset in serviceResponse['presets']['preset']: %}
      <tr>
       <td><img src="{{ preset['ContentItem']['containerArt'] | default('') }}" width="50" height="50" onerror="this.style.display='none'"></td>
       <td class="colWide">
         <table class="colWide">
           <tr class="colName"><td>{{ preset['ContentItem']['itemName'] | default('') }}</td></tr>
           <tr class="colSource"><td>{{ preset['ContentItem']['@source'] | default('') }} (preset # {{ preset['@id'] | default('') }})</td></tr>
         </table>
       </td>
       <td class="colHide">{{ preset['ContentItem']['itemName'] | default('') }}</td>
       <td class="colHide">{{ preset['ContentItem']['@source'] | default('') }}</td>
       <td class="colHide">{{ preset['ContentItem']['@type'] | default('') }}</td>
       <td class="colHide">{{ preset['ContentItem']['@location'] | default('') }}</td>
       <td class="colHide">{{ preset['ContentItem']['@sourceAccount'] | default('') }}</td>
       <td class="colHide">{{ preset['@id'] | default('')}}</td>
      </tr>{% endfor %}
    </tbody>
  </table>  

  {% endif %}
```


# Recently Played List
Displays the recently played content list for a given device.  

The list is automatically syncronized (if websockets are enabled) when a device updates the recently played list.

#### Limitations
There is currently no tap-action support to select the recent item for play.  I am still researching ways to accomplish that - stay tuned.

#### Screenshot Examples:
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/972cf80d-e688-4f03-86c6-52ff6fece10a)

#### Requirements
The following are required in order to use this dashboard:
- [Lovelace HTML Jinja2 Template Card](https://github.com/PiotrMachowski/Home-Assistant-Lovelace-HTML-Jinja2-Template-card) is used to display the list.
- `configuration.yaml` template definitions (see yaml below).

#### YAML - configuration.yaml
The following must be added to your `configuration.yaml` (or equivalent `template` definitions file).  It is a trigger that detects when the recent list changes on the device, and updates a sensor with the updated list.  The `Lovelace HTML Jinja2 Template Card` detects the change, and updates the dashboard.

You will need to change the `media_player.your_soundtouch_device_entity_id` below to your main SoundTouch device entity_id.
```
# Bose Recent Station List Update Template Sensor.
# Detects when the Bose Recent Station List changes, and updates the 
# 'bose_recent_list.serviceResponse' sensor with a service response.
# IMPORTANT - Always set the sensor name and unique_id to match.
  - trigger:
      - platform: state
        entity_id:
          - media_player.your_soundtouch_device_entity_id  # <- change entity_id  
        attribute: soundtouchplus_recents_lastupdated
    action:
      - service: soundtouchplus.recent_list
        data:
          entity_id: "{{ trigger.entity_id }}"
        response_variable: service_response
    sensor:
      - name: bose_recent_list
        unique_id: bose_recent_list
        state: "{{ state_attr(trigger.entity_id, 'soundtouchplus_recents_lastupdated') }}"
        attributes:
          serviceResponse: "{{ service_response }}"
```

#### YAML - Lovelace UI Card
Add the following YAML (without modifications) to a dashboard of your choice.
```
Lovelace UI card to display recent station list in HTML format.
Note that there is no tap-action to the list.
The list is updated when a user stores a preset (e.g. via SoundTouch App, press and hold preset on speaker, via API, etc).

type: custom:html-template-card
title: Bose SoundTouch Recent List
ignore_line_breaks: true
always_update: false
content: >
  {% set serviceResponse = None %} 

  {% if has_value('sensor.bose_recent_list'): %}

  {%   set serviceResponse = state_attr('sensor.bose_recent_list','serviceResponse') %}

  {% endif %} 

  {% if serviceResponse == None: %}  
    <div>Recent list is empty</div>
  {% else: %} 

  <style>
    table, td {
        border: none;
        padding: none;
        margin: none;
        text-align: left;
    }  
    .colName {
        display: normal;
        text-align: left;
        vertical-align: middle;
        font-size: larger;
    }
    .colSource {
        display: normal;
        text-align: left;
        vertical-align: middle;
        font-size: xx-small;
    }
    .colHide { 
        display:none;
    }  
    .colWide { 
        padding-left: 6px;
        width: 90%;
    }  
  </style> 

  <table class="colWide">
    <thead class="colHide">
      <tr>
        <th>containerArt</th>
        <th>itemName</th>
        <th>@source</th>
        <th>@type</th>
        <th>@location</th>
        <th>@sourceAccount</th>
      </tr>
    </thead>
    <tbody>{% for recent in serviceResponse['recents']['recent']: %}
      <tr>
       <td><img src="{{ recent['ContentItem']['containerArt'] | default('') }}" width="50" height="50" onerror="this.style.display='none'"></td>
       <td class="colWide">
         <table class="colWide">
           <tr class="colName"><td>{{ recent['ContentItem']['itemName'] | default('') }}</td></tr>
           <tr class="colSource"><td>{{ recent['ContentItem']['@source'] | default('') }} (created on {{ ((recent['@createdOn'] | default(0)) | int) | timestamp_custom('%Y/%m/%d %H:%M:%S') }})</td></tr>
         </table>
       </td>
       <td class="colHide">{{ recent['ContentItem']['itemName'] | default('') }}</td>
       <td class="colHide">{{ recent['ContentItem']['@source'] | default('') }}</td>
       <td class="colHide">{{ recent['ContentItem']['@type'] | default('') }}</td>
       <td class="colHide">{{ recent['ContentItem']['@location'] | default('') }}</td>
       <td class="colHide">{{ recent['ContentItem']['@sourceAccount'] | default('') }}</td>
      </tr>{% endfor %}
    </tbody>
  </table> 

  {% endif %}
```