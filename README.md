# Arduino Modbus RTU Master example with the IS4320: read a Holding Register

This Arduino example reads one Holding Register from a Modbus Slave with the [IS4320](https://www.inacks.com/is4320), an I2C Modbus RTU Master chip. It reads Holding Register 0 with Function Code 3 every second, and prints its value on the Serial Monitor.

No INACKS library is needed, only the standard Arduino `Wire` library.

For one example of each Function Code, see [ISXMPL4320ex7](https://github.com/inacks/ISXMPL4320ex7).

---

## How It Works

The Arduino writes and reads a few I2C registers of the IS4320. The IS4320 does the Modbus RTU part: it builds the frame, sends it to the Modbus Slave, waits for the Response and checks it.

At the start, the example sets the baud rate, the parity and the stop bits. Then it repeats these steps:

1. **Write the Request:** the Slave address, the Function Code, the first register and the quantity.
2. **Execute the Request:** write 1 to `REQ_EXECUTE`.
3. **Wait for the Response:** read `RES_STATUS`. The IS4320 holds this I2C read (clock stretching) until the Response arrives or the timeout ends.
4. **Read the result:** 2 means that the Modbus Slave received the Request and answered.
5. **Read the data** from `RES_DATA1`.

This is the code, in short:

```cpp
// 1. Write the Request:
writeIS4320Register(REQ_SLAVE, 1);     // Modbus Slave Address
writeIS4320Register(REQ_FC, 3);        // Function Code
writeIS4320Register(REQ_STARTING, 0);  // First Holding Register to read
writeIS4320Register(REQ_QTY, 1);       // Quantity of registers

// 2. Execute the Request:
writeIS4320Register(REQ_EXECUTE, 1);

// 3 and 4. Wait for the Response and read the result:
uint16_t status = readIS4320Register(RES_STATUS);

// 5. Read the data:
if (status == 2) {
  uint16_t data = readIS4320Register(RES_DATA1);  // Holding Register 0
}
```

---

## Hardware Setup

- **Arduino UNO**
- **[Kappa4320Ard](https://www.inacks.com/kappa4320ard)**, the evaluation board of the IS4320. It is an Arduino shield with an RS485 interface and plugs directly into the Arduino UNO.
- **A Modbus RTU Slave** on RS485. It can be a real device, or a PC with a USB to RS485 adapter and the [pyModSlave](https://sourceforge.net/projects/pymodslave/) software.

Jumpers of the Kappa4320Ard for the Arduino UNO:

- **I2C Speed Selector:** 100 kHz
- **I2C Pullup Voltage:** 5 V

Set the jumpers before you power the board. Connect the Modbus Slave to one of the two RJ45 connectors: pin 5 is A, pin 4 is B and pin 8 is Common. Leave pin 7 unconnected, because it goes to the Vin pin of the Arduino. These connectors are for RS485 only, do not connect them to an Ethernet network.

---

## How to Test It

1. Configure the Modbus Slave with these values:

   | Setting | Value |
   |---|---|
   | Slave Address | 1 |
   | Baud Rate | 19200 |
   | Parity | Even |
   | Stop Bits | 1 |

   In pyModSlave, also set **Start Addr** to 0 in the Holding Registers table.

2. Open `ISXMPL4320ex5.ino` with the Arduino IDE and upload it to the Arduino UNO.
3. Open the Serial Monitor at 9600 baud. If Holding Register 0 of the Slave is 1234, the example prints this every second:

   ```
   Holding Register 0 content = 1234
   ```

If something is wrong, the example prints the reason. For example, `Timeout, the slave did not answer.` means that no Response arrived: check the wiring and the settings of the Slave. `Unknown Error` can mean that the Arduino cannot communicate with the IS4320: check the two jumpers and that the board is well plugged in.

---

## More Info

- [IS4320 product page](https://www.inacks.com/is4320): datasheet (ISDOC141) and purchase
- [Kappa4320Ard product page](https://www.inacks.com/kappa4320ard): user manual (ISDOC160) and purchase
- [INACKS website](https://www.inacks.com)
