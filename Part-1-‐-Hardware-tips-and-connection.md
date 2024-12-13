The Hardware tips and connection are described in the following steps:
1. Irrigation system (example)
2. Electrically controlled valves
3. Zone control valve smart switches or smart controller 
4. Soil moisture sensors

# 1. Irrigation system (example) 

I am not going to discuss the plumbing of a garden irrigation system here because it will depend very much on your garden. There are plenty of YouTube videos on the subject. 


![Garden overview (1)](https://github.com/user-attachments/assets/deaca3c3-68e6-4621-96ee-8a1f5b14b82e)

The minimum you need to automate an irrigation system is one electric valve. Larger gardens, or those with different types of watering will be organised in zones, and have one valve for each. 

I have four zones: a meadow and two lawns, each with one pop-up sprinkler, and a fourth zone used for patio pots with about 12 low pressure mini-sprinklers (one per pot).

![Popup sprinkler after installation - meadow](https://github.com/user-attachments/assets/08b3e89b-e47a-48af-bd68-4bb599ff5806)
![Popup sprinkler after installation - upper lawn](https://github.com/user-attachments/assets/b4b414fd-e957-40b8-96eb-545701d343a8)
![Popup sprinkler after installation - lower lawn](https://github.com/user-attachments/assets/b172d92e-5384-4e98-a295-15a3fa90077e)
![Popup sprinkler after installation - pot 1](https://github.com/user-attachments/assets/5decf9af-729e-4a3f-bd5d-3737e64964a7)
![Popup sprinkler after installation - pot 2](https://github.com/user-attachments/assets/9a1b9258-b251-4893-b569-0d73f16e6709)

# 2. Electrically controlled valves

There are several electrically controlled valves available, usually requiring 24VAC at 1 Amp.
I use Hunter PGV Jar top valves:

![Hunter PGV jar-top valve](https://github.com/user-attachments/assets/c64ee78c-7eaf-4eb6-8e6b-d5897b7152b2)

All four are connected to a manifold, installed in a in a box buried in the garden. 

![Electric zone valve manifold during installation](https://github.com/user-attachments/assets/bfa1274c-0901-42f4-a605-75083377c4de)

My control electrics are in the garage. You will need a 24AC transformer. Only one zone is operated at a time, so the transformer just needs to be rated for one valve. 2A is recommended to be on the safe side. 
If you have a B-Hyve controller, it can use the same power supply.  
The power supply may be connect to the mains with a plug or via a fused isolation switch. My installaton is shown here only as an example. 

![GAIL Garden irrigation electrics](https://github.com/user-attachments/assets/b2bd4ff1-a05c-4a11-a851-8f4bd3e84439)

If unsure, consult an electrician.


# 3. Zone control valve smart switches or smart controller 

It is sufficient for this blueprint to operate each zone valve with a smart switch, rated at at least 24V and 1A. Most of those on the market have much higher ratings.  
A smart controller is unnecessary, but since I already had an Orbit B-Hyve controller, I designed the blueprint to work with that as well. 
The blueprint therefore works either with smart switches or with an Orbit B-Hyve controller that takes the role of switching (only). 

## 3.1 Alternative 1: Smart switches 

This blueprint is self-contained and requires no more than to connect the zone control valves to smart switches. I recommend just that for new installations. 

Any smart switch with the appropriate rating for the valves will do. 

### Example 1 - WiFi Smart switch 

I have successfully used the Sonoff Pro 4-gang smart switch in other applications: 

![SONOFF 4CH Pro smart switch](https://github.com/user-attachments/assets/a1ca0f06-cd0a-446b-877f-20ea2daf9847)

This switch rated at 240V and 10A.
The unit is mains powered, but the relays are isolated from the mains (unlike the simple 4CHR model). 
The two-way switching in not necessary; simple normally-open (NO) relays will suffice, but they must be isolated from the mains voltage.  

SONOFF switches are WiFi connected via the local LAN (no cloud). They are set up using the SONOFF app and integrated into Home Assistant with the SONOFF integration. 

 
![SONOFF integration logo](https://github.com/user-attachments/assets/c8ec9271-dc24-4881-85fb-1b9ab8a78ce3)


### Example 2 - Zigbee Smart switch 

I have also successfully used a Zigbee smart switch like this one 

![Project GAIL - Generic Zigbee 4-channel smart switch](https://github.com/user-attachments/assets/9fb48439-5f24-4256-bebb-d4baf09028b5)

However, note that these are not always fully compatible with Home Assistant. I connected using ZHA but the switches showed up as lights! I got around this by writing template sensors to convert the domain from switch to light and vice-versa, like this:

```
switch:
  - platform: template
    switches:
      zone_valve_1:
        unique_id: "efa97f10-cf07-4a1a-8104-05d7abcbdf87"
        friendly_name: "Zone Valve 1"
        value_template: "{{ is_state('light.zone_valve_1', 'on') }}"
        icon_template: mdi:toggle-switch
        turn_on:
          action: light.turn_on
          target:
            entity_id: light.zone_valve_1
        turn_off:
          action: light.turn_off
          target:
            entity_id: light.zone_valve_1`    
```

### Example 3 - ESPHome board

If you prefer a more DIY approach, there are several ESP32 relay boards on the market that can be programmed with ESPHome, 

![Example ESP32 4-Channel relay board](https://github.com/user-attachments/assets/7ea246cf-850b-4a94-be98-2af3cf9959af)

  

## 3.2. Alternative 2: Orbit B-Hyve smart controller (4 or 8 zones)

In my case I already had an Orbit B-Hyve 4-zone irrigation control system in place. There was no call to replace it, so I used it. 

![Screenshot 2024-12-06 at 13 14 06](https://github.com/user-attachments/assets/ad742b41-5ba2-449d-88ca-59a781acf3d6)


This blueprint only uses it as a smart switch, so its own program is turned off (but is nice to have as a fallback if needed). It is connected to Home Assistant using the  **Orbit B-Hyve** integration. 

![Screenshot 2024-12-06 at 13 00 06](https://github.com/user-attachments/assets/4ac0ce2d-df91-4370-bd64-8c0bb8fce13c)

This integration presents the zone switches to Home Assistant as domain type 'switch'. HOWEVER, if you turn on a B-Hyve zone like an ordinary switch, it automatically turns off after 10 minutes. For longer watering periods with this integration, it is necessary to use the methods 'start watering' and 'end watering' instead.

The blueprint therefore incorporates a selector for the valve control type. The default is 'Switch'. If instead 'B-Hyve' is selected, then the blueprint calls the special 'start watering' and 'end watering' functions instead of switch on and off to ensure that the full watering time is available. 

# 4. Soil moisture sensors

Any sensor type that provides soil moisture as a percentage can be used. One is required per zone and they should be positioned to give a reading that is representative of the soil moisture for the zone as a whole.  

#### Example
I am using Ecowitt WH51 Wireless Soil Moisture sensors and they have proved very reliable. 

![Ecowitt WH51 Wireless Soil Moisture sensor](https://github.com/user-attachments/assets/51e4182a-fd1e-4284-8983-d1496b79fbaa)

They transmit with the relatively low frequency of 925 MHz in North America or 868 MHz in Europe. This gives them a good range to transmit the length of a large garden. 

As well as a sensor per zone, you need a GW1100 gateway to connect up to eight of them to WiFi. 

![Ecowitt GW1100 Gateway](https://github.com/user-attachments/assets/a91fdb4e-b5a7-4a0a-9471-5c1a29eac211)

This is then connected to Home Assistant using the EcoWitt integration.

![Screenshot 2024-12-06 at 12 59 46](https://github.com/user-attachments/assets/d348435e-6ffc-48ff-942b-0bdc7dc8a657)


---
If you find any of the ideas in this repository useful, please [Buy Me a Coffee](https://buymeacoffee.com/andysymons)