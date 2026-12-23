# Temperature-Controlled Fan

An Arduino fan that speeds up and slows down on its own to hold a set temperature, housed in a 3D-printed enclosure. A proportional-integral (PI) controller reads the temperature, compares it to the target, and adjusts the fan speed to close the gap.

> **Status:** Work in progress. The Python thermal model and PI simulation are done. Code will be added here as it is cleaned up.

## How it works

1. **Measure:** The Arduino reads the temperature from a sensor.
2. **Compare:** It finds the error, which is the difference between the measured temperature and the setpoint.
3. **Control:** The PI controller turns that error into a fan speed. The proportional term reacts to the current error, and the integral term builds up over time to remove any steady offset.
4. **Act:** The Arduino drives the fan at that speed, and the loop repeats.

## Development approach

- **Simulation first:** A Python thermal model of the system is used to simulate the PI controller and choose gains before running on hardware.
- **Hardware-in-the-loop testing:** An Analog Discovery 2 stands in for parts of the physical system so the Arduino controller can be tested against known signals.

## Hardware

- Arduino Uno (from the Arduino Starter Kit)
- Temperature sensor
- Fan and driver circuit
- 3D-printed enclosure
- Analog Discovery 2 (for testing)

## Repository layout (planned)

```
python/     Thermal model and PI controller simulation
arduino/    PI controller sketch
cad/        SolidWorks models and print-ready STLs for the enclosure
```

## Roadmap

- [x] Python thermal model
- [x] PI controller simulation
- [ ] Arduino PI controller sketch
- [ ] Hardware-in-the-loop testing with the Analog Discovery 2
- [ ] Print and assemble the enclosure
- [ ] Add a wiring diagram, photos and response plots

## Author

Adam Talma
