Modules-A circuit board, or many circuit boards, that together obtain data. And then present, store, and transfer that data to an application.
This is basically IOT (Internet of things). And the modules are the devices that record and send the data to the end points.

A module can be made of many items. The basic item is the NodeMcu 12e board, and then sensors added as needed.
- ex. NodeMcu 12e, dht22 sensor.
This would be a basic thermometer.
---

A module is made of 2 main parts.
1. A NodeMcu 12e and sensors
2. The code that runs the NodeMcu 12e (ino file)

An example of the base code (Minimal code that will compile and run on the NodeMcu)
```c
void setup() {
  // put your setup code here, to run once:
}

void loop() {
  // put your main code here, to run repeatedly:
}
...