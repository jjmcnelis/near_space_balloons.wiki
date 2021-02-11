# Comms

Communicate with the balloon payload directly via LoRa radio. And broadcast an encrypted signal (for a little redundancy) to all LoRaWAN gateways, which then send the data to the cloud via TheThingsNetwork service. (I plan to set one up at launch site.)

## Methods

TX/RX to the ground on 915 MHz band (~900-928); GPS positions at very high rate, payload telemetry at much lower rate.

* position (high rate)
* measurements (low rate)

## Technology

### LoRa 

https://www.thethingsnetwork.org/article/lorawan-distance-world-record

### LoRaWAN


