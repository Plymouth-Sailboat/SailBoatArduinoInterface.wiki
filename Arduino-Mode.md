The Arduino have multiple low-level controller (called Modes in our case) depending on the task you want it to have.
To change the Mode, the PC has to send a message to the Arduino, asking it to change the mode.

## Standby Mode
When the arduino starts, it goes directly into standby mode. It does nothing but acquire sensors data and send them to the PC.

## Rudder-Sail Control Mode
In this mode, the arduino gets the control message from the PC and acts them directly to the rudder and the sail. As such, the control message should contain the input angle of the rudder, and the input angle of the sail.

## Heading Control Mode
In this mode, the arduino gets a heading message from the PC and calculates the optimal rudder and sail angle according to the input heading and wind direction.

## RC Mode
The RC Mode is a special mode. In this mode, the arduino ignores the PC control messages and only acts according to the Radio Controller Receiver.
This mode can be activated by the PC or a Radio Controller itself (with a special combination).