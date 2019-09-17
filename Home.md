# Random notes

## Requirements

- Covert channels (power)
- Power consumption (smartphone class of devices)
- Automatic (could be run in a CI)
- Open Source software

## Related Work

- https://archive.fosdem.org/2019/schedule/event/sdr_em_sidechannel_attacks/

### SPA DPA CPA

Power analysis attacks seem to be only feasible in controlled environments with high attacker control. The attack targets were mostly microcontrollers with <100MHz frequency while the measurement was taken with a sampling rate of at least the double frequency. Even then attacks on cryptography rely on statistical models and are only successful with a probability.
Attacks on more complex systems such as PCs or smartphones were either timing attacks where the attacker injected an error and could measure the error handling or attacks on the power consumption of integrated peripherals such as displays.

In a realistic scenario on modern hardware the required measurement precision is unlikely to be reached by an attacker. Multicore systems, periphery and batteries/capacities generate high amounts of noise and CPU frequencies of >1GHz would require sampling rates of >2-5GSa/s. Furthermore this kind of attack requires direct hardware access.

On the other hand electromagnetic emissions can already be exploited with less effort and can be measured multiple meters away. They can also be mitigated much harder than a power side channel.

The only feasible attack via power would be on the usage of peripherals and applications that generate characteristic patterns over longer periods of time. E.g. the startup of an app that takes serveral seconds could be measured with a few hundred samples per second to determine the currently running app. Also the length of a password might be retrieved by measuring the power change due to display and touch input.

## Devices / Software

- https://sigrok.org/wiki/Main_Page (The *Hardware support* page may be interesting).
- https://fuchsia.googlesource.com/zedmon/
- https://www.msoon.com/online-store/High-Voltage-Power-Monitor-Part-Number-AAA10F-p90002590
