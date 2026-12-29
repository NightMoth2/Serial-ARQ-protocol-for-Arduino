# Serial ARQ protocol for Arduino

A pair of serial communication implementations for exchanging short messages between an Arduino and a PC running RobotBASIC. The project uses a text-oriented frame format and Stop-and-Wait Automatic Repeat reQuest (ARQ): a sender waits for an acknowledgment before advancing to the next frame, and retransmits when an acknowledgment is not received. The sequence number alternates between `0` and `1` so a receiver can recognize and discard duplicate frames.

The repository provides the Arduino-side C++ implementation and the PC-side RobotBASIC implementation. They are intended to use the same framing, handshake, timeout, and retry settings. The ARQ layer provides delivery acknowledgment and synchronization; it does not include a checksum or encryption.

## Repository contents

- `Arduino_side/RBSerial_02.h` and `Arduino_side/RBSerial_02.cpp` — Arduino `RBSerial` class, frame parser, transmit/receive state machines, and higher-level communication methods.
- `Arduino_side/KB_Aux.h` and `Arduino_side/KB_Aux.cpp` — helper for converting `double` values to text on Arduino.
- `PC_side/RobotBasic/RBSERIAL_02.BAS` — RobotBASIC implementation and its library initialization/configuration block.
- `Arduino ARQ Protocol.png` — protocol diagram.

## Frame format

A frame has the form:

```text
[ sequence label type argument ]
```

The spaces above are explanatory only; they are not sent. Frames are sent as contiguous characters, for example `[0T?]`.

| Field | Meaning |
| --- | --- |
| `[` and `]` | Start and end delimiters |
| `sequence` | Alternating ASCII character `0` or `1`; managed by the ARQ implementation |
| `label` | One-character identifier for the value or command; `#` is reserved for protocol handshakes |
| `type` | `?` requests a value, `=` sets a value, and `@` reports a value |
| `argument` | Text value for `=` and `@`; a `?` request has no argument |

Examples (sequence numbers are illustrative and normally assigned automatically):

- `[0T?]` — request the value identified by `T`.
- `[1T@21.3]` — report `21.3` for `T`.
- `[0P=75]` — set `P` to `75`.

The argument limit is 16 bytes. Arguments are text, not arbitrary binary payloads; do not use frame delimiters or reserved handshake values as application data. A handshake uses label `#`, type `@`, and an argument such as `+` (ACK), `-` (NAK), `>` (ready), or `!` (reset). These frames are generated and handled by the protocol implementation.

## How the exchange works

1. The sender transmits a data frame with its current sequence number and waits for an ACK carrying the opposite sequence number.
2. If the matching ACK arrives, the sender advances its sequence number. If it does not arrive, the sender retries within the configured attempt limit.
3. The receiver accepts the expected sequence number, acknowledges it, and advances its expected number. A repeated or out-of-order frame is not treated as a new accepted message.
4. Higher-level communication methods retry and reset the protocol state after repeated failures or prolonged receive failures. A reset returns both peers to the initial sequence state.

ACK confirms that a frame was received; it does not mean the application is ready to process another request. The optional `RDY` message is a separate readiness indication.

## Requirements and matching settings

- Arduino board with a `HardwareSerial` port and the Arduino core.
- A PC with RobotBASIC and access to a serial port.
- A serial connection between the selected PC and Arduino ports. Configure the same baud rate and compatible serial-port settings at both ends; the baud rate is chosen by the application, not fixed by this library.
- Configure the RobotBASIC constants to match the Arduino definitions in `RBSerial_02.h`. In particular, keep the frame/argument limits, ACK behavior, response wait, and retry settings consistent. The checked-in defaults include a 500 ms response wait, 10 ms serial receive timeout, 5 basic ARQ attempts, and double ACK enabled (`DOUBLE_AKN` / `RBS_DOUBLE_AKN`).

## Arduino-side usage

Add `RBSerial_02.cpp`, `RBSerial_02.h`, `KB_Aux.cpp`, and `KB_Aux.h` to the Arduino sketch or install them as a library. Create an `RBSerial` instance, start the chosen hardware serial port, and pass its address to the instance. For example:

```cpp
#include "RBSerial_02.h"

RBSerial link;

void setup() {
  Serial.begin(115200);        // Use the same baud rate on the PC
  link.addSerial(&Serial);
}

void loop() {
  if (link.commReceive()) {
    char label = link.getParsedLbl();
    char type = link.getParsedType();
    char *argument = link.getParsedArgArrPtr();

    // Handle the accepted application frame here.
    // For a GET request, prepare an '@' response with the same label.
    (void)label;
    (void)type;
    (void)argument;
  }
}
```

`commReceive()` polls for and processes an incoming frame with ARQ handling. Check the parsed label/type and handle the application message only when it returns `true`. For example, answer a request by calling `link.commSendParsedFrame(label, '@', value)` with a value of a supported type. Send a set-type message with `link.commSendParsedFrame(label, '=', value)`. The class has overloads for `int`, `double`, `unsigned long`, `char`, and a character array plus its length. `commInquiryData(label)` is the higher-level request-and-receive method for a master that initiates a GET; inspect the parsed fields after it succeeds.

The example is a usage outline, not a complete application: application-specific request handling, error reporting, and pin/port selection must be supplied. On boards with multiple hardware UARTs, use the same selected port on both ends (for example `Serial1` instead of `Serial`).

## PC-side usage (RobotBASIC)

1. Open `PC_side/RobotBasic/RBSERIAL_02.BAS` in RobotBASIC and include its library code in the PC application using the method supported by your RobotBASIC project.
2. Execute the library initialization block (`Init_lib_RBS:`) once before using the protocol routines. Configure the serial port and baud rate in the application using RobotBASIC's serial facilities; the library source does not select or open a particular COM port.
3. For a master-initiated read, call `RBS_commInquiryData(label)`. It sends a GET request and waits for the response; use its returned success value and the parsed fields (`_RBS_parsed_lbl`, `_RBS_parsed_type`, and `_RBS_parsed_arg_str`) to process the reply.
4. To transmit an application frame, call `RBS_commSendParsedFrame(label, type, value)` with `type` set to `"="` or `"@"` as appropriate. For a peer that waits for incoming frames, call `RBS_commReceive()` regularly and handle the parsed fields when it reports success.

The RobotBASIC file contains the protocol library, not a ready-to-run PC application: add your own serial-port setup and application logic. Follow the call/return conventions used in the `.BAS` file when calling its subroutines from your program.

## Tuning and troubleshooting

- Verify both ends use the same baud rate, selected serial ports, frame definitions, ACK mode, and timeout/retry settings.
- Ensure the PC application regularly services receive operations when acting as a listener; the protocol does not create an application-level background task.
- Check that the argument is no longer than 16 bytes and that frame delimiters are not included in application values.
- If frames are repeatedly retried or communication resets, check wiring/USB serial selection and settings first. The configured response wait is 500 ms by default.
- `RDY` is a readiness signal, not an ACK. Do not treat successful frame acknowledgment alone as proof that the application completed a command.

## References

1. GeeksForGeeks, [“Stop and Wait ARQ”](https://www.geeksforgeeks.org/computer-networks/stop-and-wait-arq/), accessed May 24, 2026.
2. G. J. Holzmann, *Design and Validation of Computer Protocols*, Prentice Hall, 1991.
3. Arduino Forum, [“Pass a reference (or pointer) of a Serial object to the function()”](https://forum.arduino.cc/t/pass-a-reference-or-pointer-of-a-serial-object-to-the-function/152276), accessed May 24, 2026.
