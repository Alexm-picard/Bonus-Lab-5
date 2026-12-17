# Bonus Lab 5: Mixing C and Assembly

An STM32L476 program whose main loop is written in ARM assembly and calls a C function. Each pass of the loop shows a counter on an SSD1306 OLED over I2C, then waits for the blue user button (PC13) to be pressed and released and toggles the green LED (PA5). The counter goes up by one each pass.

| File | What it is |
| --- | --- |
| `Bonus_lab_5_s.s` | The assembly main loop, based on Yifeng Zhu's template |
| `Bonus_Lab_5_c.c` | C functions that set up the OLED and draw the counter |

## Build in Keil

Copy the assembly template into a new folder, then copy the stepper motor lab's C file into that folder. Open Keil from the C file, right-click Source Group 1, choose Add Files and add the assembly file. Once the OLED is connected, it is ready to run.
