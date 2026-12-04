<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Our project involves a hazard detection system, in which we have three verification inputs and one enable input (which must always be at logic 1).
It operates on the principle that if any of the three verification inputs is activated or set to logic 1, the alarm output is set to logic 1 and the LOAD output is deactivated. Conversely, if all verification inputs are at logic 0 and the enable input is at logic 1, the LOAD output is active and the alarm output is deactivated.

## How to test

BP-Logic Guard – Integrated Circuit Testing Procedure

Objective: To verify that the BP-Logic Guard operates correctly by testing its inputs, outputs, and logic functions.

1. Inspect the IC: Check the integrated circuit for visible damage and verify that all pins are correctly identified.
2. Connect the power supply: Connect pin 8 to +5 V (VCC) and pin 7 to GND.
3. Connect the input signals: Connect switches to the four input pins:
   * Pin 1: A – High Temperature
   * Pin 2: B – Overload
   * Pin 3: C – Emergency
   * Pin 4: D – System Enable
4. Connect the output indicators: Connect a red LED with a resistor to pin 5 (ALARM) and a green LED with a resistor to pin 6 (LOAD).
5. Turn on the power supply: Apply 5 V and verify that the circuit receives power correctly.
6. Test the normal operating condition: Set A = 0, B = 0, C = 0, and D = 1. The green LED should turn ON, and the red LED should remain OFF.
7. Test the temperature alarm: Set A = 1. The red LED should turn ON, and the green LED should turn OFF.
8. Test the overload alarm: Set B = 1 while the other alarm inputs are 0. Verify that the red LED turns ON.
9. Test the emergency alarm: Set C = 1. Verify that the red LED turns ON and the green LED should turn OFF.
10. Test the system disabled condition: Set A = 0, B = 0, C = 0, and D = 0. Both LEDs should remain OFF.
11. Test multiple fault conditions: Activate two or more alarm inputs simultaneously. The red LED should remain ON.
12. Verify the truth table: Test all 16 possible input combinations and compare the results with the expected outputs.
13. Record the results: Document each input combination, the expected outputs, and the actual outputs.
14. Evaluate the IC: The BP-Logic Guard passes the test if all output conditions match the truth table.

### Expected output behavior

| Condition | Red LED (ALARM) | Green LED (LOAD) |
| :--- | :--- | :--- |
| No faults, enabled | OFF | ON |
| High temperature | ON | OFF |
| Overload | ON | OFF |
| Emergency | ON | OFF |
| System disabled, no faults | OFF | OFF |

## External hardware

The BP-Logic Guard 01 is a rectangular digital integrated circuit with a black housing and eight metallic pins, arranged in two rows of four pins, one on each side. Its package has a small notch at one end, which helps identify the correct component orientation and locate the first pin.

Its surface displays the name BP-Logic Guard 01 and a panda symbol. It has connections for a +5 V power supply (VCC), ground (GND), four digital inputs (A, B, C, and D), and two digital outputs (Y1 and Y2). Its compact design makes it suitable for integration into breadboards and electronic circuits.
