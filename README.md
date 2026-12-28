# Aircraft Cabin Environmental Control System

A design study for a system that controls the temperature, pressure and air quality of an airliner cabin from taxi to landing. It uses five sensors and three actuators in a closed loop. Individual assignment for EE034-4-2-SNA Sensors and Actuators at Asia Pacific University, by Abdelrahman Aly Nassar.

This is a paper design. It has not been built, simulated or certified.

![Control and redundancy diagram](images/redundancy_and_control.png)

## Sensors

| Measures | Sensor | Why it was chosen |
|---|---|---|
| Temperature | Platinum RTD (Pt100) | Accurate to ±0.1 to 0.3 °C, linear, low drift |
| Cabin pressure | Capacitive pressure transducer | Responds in 1 to 10 ms, fast enough for a decompression |
| CO₂ | NDIR infrared sensor | No consumables, 10+ year life |
| Humidity | Capacitive humidity sensor | Solid state, less than 1.5% RH hysteresis |
| Airflow | Pitot-static tube with differential pressure sensor | No moving parts |

The Pt100 follows `R = 100 × (1 + 0.00385 × T)`, so its resistance rises by 0.385 Ω for each °C.

## Actuators

| Controls | Actuator | Control method |
|---|---|---|
| Cabin pressure | Motorized outflow valve | PI with a ±0.2 kPa deadband |
| Ventilation | Variable-speed brushless DC blower | Speed rises with CO₂ and humidity |
| Temperature | Modulating air-mixing valve | PID around 22 °C |

The blower speed is set by:

```
RPM = 2000 + 0.5 × (CO2 - 1000) + 10 × (RH - 45)
```

with CO₂ in ppm and relative humidity in %.

## Safety features

- A second temperature, pressure and CO₂ sensor, with a fault flag when a pair differs by more than 5%
- A standby controller that takes over if a 50 ms watchdog timer expires
- Manual override from the cockpit

## Estimated savings

| | Estimate |
|---|---|
| Cabin air system energy | 20 to 25% less |
| Total fuel per flight | 0.4 to 0.75% less |
| CO₂ per long-haul flight | 1.2 to 2.3 tonnes less |

These are estimates for an aircraft that burns 100,000 kg of fuel per flight. They assume that the cabin air system uses 2 to 3% of the fuel.

## Next steps

- Add a third sensor of each type. With two, the system can detect a disagreement but cannot tell which sensor is wrong.
- Simulate the control loops and tune the gains.
- Add a separate VOC sensor, because the NDIR sensor only measures CO₂.

## System overview

![System diagram](images/system_diagram.png)
