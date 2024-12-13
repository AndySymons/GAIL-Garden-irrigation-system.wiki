The Integration and configuration steps are:
1. Install a weather forecast integration
2. Define Home Assistant helpers needed by the blueprint 
3. Install an optional logging file to track the operation of the irrigation automation 
4. Install the blueprint and script
5. Create a dashboard
6. Create an automation to actually do the work
7. Test the automation  


### 1. Install a weather forecast integration

You can use any weather forecast integration that provides the forecast precipitation for the following day in the usual format. They have a standard data interface for Home Assistant.
I use the Norwegian Meterologisk Institutt integration.

![Screenshot 2024-12-06 at 13 12 36](https://github.com/user-attachments/assets/80bd602d-23fc-4698-b1d3-18585f950a3e)


### 2. Define Home Assistant helpers needed by the blueprint  

The following are required for each zone, though you can share over some or all zones if you want to contrain those zones to the same values: 

| Name                     | Type         | Permitted values | Unit of measurement | Use                               |
|--------------------------|--------------|------------------|---------------------|-----------------------------------|
| Threshold soil moisture  | Input Number | 0 ... 100        | Percentage | The soil moisture percentage below which the zone will not be watered  | 
| Target soil moisture     | Input Number | 0 ... 100        | Percentage | The soil moisture percentage at which watering will stop   | 
| Maximum watering time    | Input Number | 0 ... 180        | Minutes    | The maximum time for which one watering session will last, regardless of the soil miosture level | 
| Default watering time    | Input Number | 0 ... 180        | Minutes    | The time for which one watering session will last if there is no available soil moisture sensor  | 

In addition a single timer helper is required, which the blueprint will use to time the watering (only one zone at a time is watered so onşt one timer is requıred).  


## 3. Install an optional logging file to track the operation of the irrigation automation 

If logging of the garden watering history is required, then 
1. Install my [logfile_entry script package](https://github.com/AndySymons/HEATHER-Home-Heating-Control-for-Home-Assistant-/blob/Version-2.x/Package%20scripts/logfile_entry.yaml) 
2. Define the logfile notification service using the [Home Assistant File integration](https://www.home-assistant.io/integrations/file/), which must therefore be installed first if you do not already have it.


## 4. Install the GAIL Garden Irrigation blueprint and required script 

-- Under construction -- 

## 5. Create a garden irrigaton dashboard

-- Under construction -- 


## 6. Create an automation to actually do the work

-- Under construction -- 

The final step is to create the automation that is actually going to control your irrigation system. 

In addition to the helpers already above, the blueprint takes the following as constant parameters

- Irrigation control valve type; switch (default) or B-Hyve (see above)
- Your weather forecast service, if applicable. If left blank then the weather forecast is not taken into account. 
- The threshold forecast precipitation deemed sufficient that no irrigation will be required, in millimetres (default 25). 
- The garden irrgiation logfile notification service, if applicable, otherwise blank

## 7. Test the automation

-- Under construction --  

---
If you find any of the ideas in this repository useful, please [Buy Me a Coffee](https://buymeacoffee.com/andysymons)
