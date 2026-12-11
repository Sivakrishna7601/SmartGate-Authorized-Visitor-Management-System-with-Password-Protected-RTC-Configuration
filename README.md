# 🚪 SmartGate – ARM7 Based Visitor Entry and Exit Management System

## 1. Project Overview

SmartGate is an embedded-based visitor entry and exit management system developed using the **ARM7 LPC2148 microcontroller** and Embedded C.

The system manages visitor entry and exit operations using predefined visitor IDs. When a visitor enters, the system validates the ID, records the entry time, and updates the number of visitors inside. When the visitor exits, the system records the exit time and calculates the total duration of stay.

An RTC peripheral is used to maintain date and time information. The system also provides an administrator mode to configure RTC settings, including day, year, date, and time.

A 16×2 LCD displays system messages, visitor ID prompts, date and time information, and administrator options. A 4×4 matrix keypad is used for password entry, visitor ID input, and administrator configuration. UART communication provides serial monitoring of visitor records and system events.

The main objective is to automate visitor management, prevent duplicate entries, maintain visitor occupancy information, and provide a simple and reliable entry and exit monitoring solution.

## 2. Project Objectives

- Automate visitor entry and exit management.
- Validate visitor IDs using a predefined ID list.
- Prevent duplicate entry of the same visitor.
- Record visitor entry date and time.
- Record visitor exit date and time.
- Calculate the duration of a visitor's stay.
- Maintain the number of visitors currently inside.
- Support a maximum of 10 active visitors.
- Provide password-protected system access.
- Implement administrator authentication.
- Allow RTC date and time configuration through the keypad.
- Display visitor information and system status on a 16×2 LCD.
- Monitor visitor records and system activities through UART communication.

## 3. Hardware Components

| S.No | Component | Purpose |
|---|---|---|
| 1 | ARM7 LPC2148 Microcontroller | Main processing and control unit |
| 2 | 16×2 LCD Display | Displays system messages, visitor details, and RTC information |
| 3 | 4×4 Matrix Keypad | Visitor ID entry, password entry, and administrator input |
| 4 | Internal RTC Peripheral | Maintains date and time |
| 5 | Push Buttons / Switches | Selects visitor entry and exit operations |
| 6 | External Interrupt Switch | Activates administrator mode |
| 7 | UART Serial Interface | Transmits visitor records and system information |
| 8 | Power Supply | Provides power to the development board |
| 9 | Connecting Wires | Hardware interconnections |

### Microcontroller Pin Connections

The following pin assignments are based on the peripheral configuration present in the source code.

| Component | LPC2148 Pin / Peripheral |
|---|---|
| UART0 TX | P0.0 |
| UART0 RX | P0.1 |
| LCD Data Lines (D0–D7) | P0.16–P0.23 |
| LCD RS | P0.8 |
| LCD EN | P0.9 |
| Keypad Rows | P1.16–P1.19 |
| Keypad Columns | P1.20–P1.23 |
| Administrator External Interrupt | P0.14 / EINT1 |
| Visitor Entry Switch | P1.24 (read in main program) |
| Visitor Exit Switch | P1.25 (read in main program) |
| RTC | Internal LPC2148 RTC peripheral |

## 4. Software and Tools Used

| Software / Tool | Purpose |
|---|---|
| Embedded C | Microcontroller programming |
| Keil µVision IDE | Writing, compiling, and debugging Embedded C programs |
| Flash Magic | Programming the LPC2148 microcontroller |
| Proteus Design Suite | Circuit design and hardware simulation |
| UART Serial Terminal | Monitoring visitor records and system messages |
| Visual Studio Code | Source code viewing and editing |
| Git and GitHub | Project version control and documentation |

### Embedded Peripherals Used

- **GPIO:** Digital input and output control.
- **RTC:** Maintains date, time, and day information.
- **UART0:** Serial communication at 9600 baud.
- **EINT1:** External interrupt for administrator mode.
- **LCD:** Displays system messages and information.
- **Keypad:** Accepts passwords, visitor IDs, and configuration values.
- **Delay Functions:** Used for timing and keypad operations.

## 5. Working Principle

The SmartGate system operates according to the following sequence:

1. **System Initialization:** The LPC2148 microcontroller initializes the external interrupt, RTC, UART, keypad, and LCD. The LCD displays the `SMART_GATE` and `SYSTEM ON` messages.

2. **System Password Authentication:** The LCD displays the system password prompt. The user enters the password using the keypad. The entered digits are displayed as asterisks and checked against the predefined password.

3. **Authentication Verification:** If the system password is correct, the system enters user mode. If the password is incorrect, an error message is displayed. After three incorrect attempts, the system is locked for 30 seconds.

4. **RTC Date and Time:** The internal RTC maintains the current time, date, month, year, and day of the week. The LCD displays the RTC information, and UART transmits the date and time.

5. **Visitor Entry Selection:** When the entry switch is activated, the system enters visitor entry mode and displays the visitor ID input prompt on the LCD.

6. **Visitor ID Validation:** The visitor enters a four-digit ID using the keypad. The controller compares the entered ID with the predefined visitor ID list, which contains IDs from 1001 to 1010.

7. **Entry Confirmation:** If the visitor ID is valid and the visitor is not already inside, the system stores the visitor ID and entry date and time. The LCD displays the entry confirmation message, and the visitor count is incremented.

8. **Duplicate Entry Prevention:** If a visitor who is already inside attempts to enter again using the same ID, the system displays `ALREADY INSIDE` and does not create another entry record.

9. **Visitor Capacity:** The system supports a maximum of 10 visitors inside at a time. When the capacity is reached, the LCD displays `GATE FULL`.

10. **Visitor Exit Selection:** When the exit switch is activated, the system enters visitor exit mode and prompts the visitor to enter their ID.

11. **Exit Validation:** The controller searches for the entered visitor ID in the active visitor records. If the ID is available, the stored entry time is retrieved.

12. **Duration Calculation:** The current RTC time is taken as the exit time. The system calculates the difference between entry and exit times and displays the duration in hours, minutes, and seconds through UART.

13. **Visitor Record Update:** After successful exit, the visitor record is removed from the active list and the visitor count is decremented.

14. **Administrator Mode:** The administrator mode is activated through the external interrupt EINT1. The LCD displays the administrator password prompt. After successful authentication, the administrator menu is displayed.

15. **RTC Configuration:** The administrator can select RTC, day, year, date, and time options using the keypad. The system accepts the required values and updates the RTC.

16. **Status Monitoring:** The LCD displays system messages and current RTC information. UART transmits visitor entry details, exit details, visitor count, duration, and authentication status.

## 6. Project Folder Structure

```text
SmartGate/
│
├── README.md
│
├── Source_Code/
│   ├── smart_gate.c
│   ├── smart_gate.h
│   ├── admin_mode.c
│   ├── admin_mode.h
│   ├── entry_mode.c
│   ├── entry_mode.h
│   ├── exit_mode.c
│   ├── exit_mode.h
│   ├── keypad.c
│   ├── keypad.h
│   ├── lcd_init.c
│   ├── lcd_init.h
│   ├── rtc_init.c
│   ├── rtc_init.h
│   ├── uart.c
│   ├── uart.h
│   ├── int_intt.c
│   ├── int_intt.h
│   ├── delay.c
│   └── delay.h
│
├── Circuit_Diagrams/
│
├── Project_Photos/
│
└── Documentation/
```

## 7. Systematic Block Diagram

The block diagram illustrates the overall architecture of SmartGate, showing the keypad input, visitor entry and exit switches, ARM7 LPC2148 microcontroller, RTC peripheral, LCD display, and UART communication interface.

<img width="920" height="540" alt="image" src="https://github.com/user-attachments/assets/bf78ecce-c2eb-4331-82e7-0943924e66d0" />


## 8. Proteus Circuit Diagram

The SmartGate circuit is designed and simulated using Proteus Design Suite.

The circuit connects the LPC2148 microcontroller with the 16×2 LCD, 4×4 matrix keypad, switches, and UART serial communication interface. The RTC is implemented using the internal RTC peripheral of the LPC2148.

The Proteus circuit is used to understand and verify the microcontroller interfacing and system connections.

### 8.1 Proteus Circuit Diagram

<img width="627" height="663" alt="WhatsApp Image 2026-12-11 at 10 46 37 PM (2)" src="https://github.com/user-attachments/assets/e58c299f-8afc-4811-9087-d4c804799ae7" />


## 9. LCD Display Results

The 16×2 LCD is used to display system startup messages, RTC information, visitor ID prompts, and administrator options.

### 9.1 RTC Date and Time Display

The LCD displays the current time and date maintained by the RTC peripheral.

<img width="1599" height="722" alt="WhatsApp Image 2026-12-11 at 10 46 36 PM (1)" src="https://github.com/user-attachments/assets/9573205f-bd74-4314-a9a5-8e2e76d690c9" />


### 9.2 Administrator Menu

The administrator menu displays the available options for RTC, day, year, date, and time configuration.

<img width="1599" height="722" alt="WhatsApp Image 2026-12-11 at 10 46 36 PM (2)" src="https://github.com/user-attachments/assets/f23f2b7b-290d-4055-ade8-ce3412672512" />


### 9.3 Visitor ID Entry

The LCD prompts the visitor to enter a four-digit visitor ID using the keypad.

<img width="1599" height="722" alt="WhatsApp Image 2026-12-11 at 10 46 37 PM (1)" src="https://github.com/user-attachments/assets/d0e93a8e-9288-479d-a64a-54d056350eae" />


### 9.4 Administrator Password

The LCD displays the administrator password prompt before allowing access to administrator functions.

<img width="1599" height="722" alt="WhatsApp Image 2026-12-11 at 10 46 37 PM" src="https://github.com/user-attachments/assets/84a6c331-f7b7-4d0d-831d-c37e70c8426b" />


## 10. Hardware Implementation

The hardware implementation demonstrates the interfacing of the ARM7 LPC2148 development board with the 16×2 LCD and 4×4 matrix keypad.

The keypad is used for entering visitor IDs and passwords, while the LCD displays the system information and user prompts. The development board switches are used to activate visitor entry and exit operations.

The hardware setup also demonstrates the actual working of the RTC display and administrator menu.

### Hardware Setup

<img width="1599" height="722" alt="WhatsApp Image 2026-12-11 at 10 46 36 PM" src="https://github.com/user-attachments/assets/d598463c-64ea-4d7e-b3bf-172a1180069c" />

## 11. UART Serial Monitoring

UART communication is used to monitor visitor activities and system information through a serial terminal.

The UART0 peripheral is configured at a baud rate of **9600**.

The system transmits the following information:

- System startup status.
- Current time.
- Current date.
- Day of the week.
- User mode status.
- Administrator authentication status.
- Visitor entry confirmation.
- Visitor exit confirmation.
- Visitor ID.
- Number of visitors currently inside.
- Visitor duration.
- Invalid visitor ID information.

The serial terminal helps monitor visitor entry and exit operations and provides additional information about the system's working status.

## 12. How to Run the Project

1. Open the SmartGate source code in Keil µVision IDE.
2. Include all required `.c` and `.h` files in the project.
3. Configure the target microcontroller as ARM7 LPC2148.
4. Compile the Embedded C source code.
5. Resolve any compilation errors and generate the HEX file.
6. Load the HEX file into the Proteus LPC2148 microcontroller model or program the physical board using Flash Magic.
7. Connect the LCD, keypad, switches, and serial interface.
8. Power ON the development board.
9. Enter the system password through the keypad.
10. Test visitor entry using the predefined visitor IDs.
11. Test visitor exit and verify the duration calculation.
12. Activate the administrator interrupt and test RTC configuration.
13. Verify the LCD messages and UART serial output.

## 13. Future Enhancements

- Integrate RFID cards for automatic visitor identification.
- Add fingerprint-based visitor authentication.
- Store visitor records permanently using EEPROM or external memory.
- Develop a PC-based visitor management application.
- Add a database to maintain complete visitor history.
- Implement IoT-based remote visitor monitoring.
- Develop a web-based administrator dashboard.
- Integrate a motor or relay for automatic gate operation.
- Add automatic report generation for visitor entry and exit records.

## 14. Author

- **Name:** [Your Name]
- **Qualification:** B.Tech – Electronics and Communication Engineering
- **Domain:** Embedded Systems

## 15. Development Tools

- Embedded C
- ARM7 LPC2148 Microcontroller
- Keil µVision IDE
- Flash Magic
- Proteus Design Suite
- Visual Studio Code
- Git and GitHub

## 16. License

This project is developed for educational and academic purposes. A license can be added to the repository according to the intended usage and distribution permissions.

- **Project Domain:** Embedded Systems
- **Department:** Electronics and Communication Engineering (ECE)
- **Project Type:** Hardware Implementation and Embedded C Programming

---

**Project:** SmartGate – ARM7 Based Visitor Entry and Exit Management System

**Controller:** ARM7 LPC2148

**Programming Language:** Embedded C

**IDE:** Keil µVision

**Simulation Tool:** Proteus Design Suite

**Communication:** UART (9600 baud)
