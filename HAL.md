The hardware abstraction layer is key to allowing nanoboot to operate on multiple platforms. Each MCU implements an implementation of the HAL.

The HAL is split into two parts: <HAL object>_base, which is defined by the core nanoboot code, and <HAL object>_impl, which is defined as part of the chip-specific HAL.

nanoboot code is ONLY allowed to make calls into the HAL, to ensure there are no platform-specific features. To ensure that only HAL compatible functions are called, nanoboot code is ONLY allowed to represent HAL objects as their base-type. To simplify the calling convention, each HAL base-type defines a <HAL object> typedef which maps to the <HAL object>_base definition.

The HAL is implemented as a series of C++ classes. The base classes are pure virtual classes, with no function implementations. Adding a new platform to nanoboot involves writing a HAL layer for the new MCU.

## GPIO
The GPIO HAL is used to emit debug LEDs to the user and read pushbuttons or other status information during boot. nanoboot does not use a port/pin system to identify pins: instead it uses a 16-bit integer to uniquely identify pins. HAL implementations are free to implement any method to map nanoboot pins to a port/pin combination on MCUs which require it. The mapping must be portable between all HAL modules (so if the nanoboot USB HAL requests a particular pin number for D+/D-, the same pin number must map correctly between the USB HAL and the GPIO HAL).
