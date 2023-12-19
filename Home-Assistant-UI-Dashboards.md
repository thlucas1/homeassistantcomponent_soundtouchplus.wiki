The following dashboards are useful to me in my environment, so I thought I would post them here in case anyone else finds them useful.

# Preset List
Displays the current SoundTouch preset list for a given device.  

#### How it Works
A template trigger is defined (via `configuration.yaml`) that will fire when the integration updates its `soundtouchplus_presets_lastupdated` attribute (e.g. an epoch datetime value).  The integration updates this attribute whenever the [preset_list](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/Services-Provided#get-preset-list) service is called directly, or when a `presetsupdated` websocket event is received from the SoundTouch device.  The websocket event can occur from a variety of ways: by the SoundTouch App when a preset is updated; by the 'press and hold' of a preset button on the phsyical device; or by the Python 3 [BoseSoundTouchApi](https://github.com/thlucas1/bosesoundtouchapi?tab=readme-ov-file#bose-soundtouch-api-python3-library) methods ([StorePreset](https://bosesoundtouchapi.readthedocs.io/en/latest/bosesoundtouchapi/soundtouchclient.html#SoundTouchClient.StorePreset), [RemovePreset](https://bosesoundtouchapi.readthedocs.io/en/latest/bosesoundtouchapi/soundtouchclient.html#SoundTouchClient.RemovePreset)).

The template trigger action calls the integrations' [preset_list](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/Services-Provided#get-preset-list) service to retrieve the current list of defined presets on the device.  The preset list is returned as service response data, which gets stored to a variable named `service_response`.

The template trigger sensor step updates the `sensor.bose_preset_list` sensor state to the same value as the `soundtouchplus_presets_lastupdated` attribute.  It also sets the `sensor.bose_preset_list` sensor `serviceResponse` attribute with the preset list data.

The template sensor can then be referenced in Lovelace UI cards that support templates.

#### Limitations
There is currently no tap-action support to select the preset for play.  I am still researching ways to accomplish that - stay tuned.

#### Screenshot Examples:
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/263ae624-9f89-4773-87b0-4730109a2538)

#### Requirements
The following are required in order to use this dashboard:
- [Lovelace HTML Jinja2 Template Card](https://github.com/PiotrMachowski/Home-Assistant-Lovelace-HTML-Jinja2-Template-card) is used to display the list.
- `configuration.yaml` trigger definitions (see below).

#### YAML - configuration.yaml
The following must be added to your `configuration.yaml` (or equivalent `template` definitions file).  It is a trigger that detects when the preset list changes on the device, and updates a template sensor attribute with the updated list.  The `Lovelace HTML Jinja2 Template Card` detects the change, and updates the dashboard.

You will need to change the `media_player.your_soundtouch_device_entity_id` below to your main SoundTouch device entity_id.
```
# Bose Preset List Update Trigger.
# Detects when the Preset List changes, and updates a template sensor with the updated list.
# IMPORTANT - Always set the sensor name and unique_id to match in the sensor step.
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

#### How it Works
A template trigger is defined (via `configuration.yaml`) that will fire when the integration updates its `soundtouchplus_recents_lastupdated` attribute (e.g. an epoch datetime value).  The integration updates this attribute whenever the [recent_list](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/Services-Provided#get-recent-list) service is called directly, or when a `recentsupdated` websocket event is received from the SoundTouch device.  The websocket event can occur from a variety of ways: by the SoundTouch App when new content is played; by the press of a preset button on the phsyical device; or by the Python 3 [BoseSoundTouchApi](https://github.com/thlucas1/bosesoundtouchapi?tab=readme-ov-file#bose-soundtouch-api-python3-library) play content methods ([PlayContentItem](https://bosesoundtouchapi.readthedocs.io/en/latest/bosesoundtouchapi/soundtouchclient.html#SoundTouchClient.PlayContentItem), [SelectPreset](https://bosesoundtouchapi.readthedocs.io/en/latest/bosesoundtouchapi/soundtouchclient.html#SoundTouchClient.SelectPreset), etc).

The template trigger action calls the integrations' [recent_list](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/Services-Provided#get-recent-list) service to retrieve the current list of recently played content on the device.  The recent list is returned as service response data, which gets stored to a variable named `service_response`.

The template trigger sensor step updates the `sensor.bose_recent_list` sensor state to the same value as the `soundtouchplus_recents_lastupdated` attribute.  It also sets the `sensor.bose_recent_list` sensor `serviceResponse` attribute with the recent list data.

The template sensor can then be referenced in Lovelace UI cards that support templates.

#### Limitations
There is currently no tap-action support to select the recent item for play.  I am still researching ways to accomplish that - stay tuned.

#### Screenshot Examples:
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/972cf80d-e688-4f03-86c6-52ff6fece10a)

#### Requirements
The following are required in order to use this dashboard:
- [Lovelace HTML Jinja2 Template Card](https://github.com/PiotrMachowski/Home-Assistant-Lovelace-HTML-Jinja2-Template-card) is used to display the list.
- `configuration.yaml` template definitions (see yaml below).

#### YAML - configuration.yaml
The following must be added to your `configuration.yaml` (or equivalent `template` definitions file).  It is a trigger that detects when the recent list changes on the device, and updates a template sensor with the updated list.  The `Lovelace HTML Jinja2 Template Card` detects the change, and updates the dashboard.

You will need to change the `media_player.your_soundtouch_device_entity_id` below to your main SoundTouch device entity_id.
```
# Bose Recent Station List Update Trigger.
# Detects when the Recent Station List changes, and updates a template sensor with the updated list.
# IMPORTANT - Always set the sensor name and unique_id to match in the sensor step.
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