# Geenie128 circuit description

The circuit is based around a STM32L407RG microcontroller. It is split on two boards to make it cheaper to manufacture through the low-cost PCB fabs, that typically have an attractive price for the 10x10cm boards, but that become a lot more expensive for larger boards. Moreover, this split design eases the process of making several design iterations.

The first board is the _core_ board, containing the microcontroller and peripherals on one side, and the first half of the keyboard on the other side.

The second board (_keyboard2_) contains only the other half of the keyboard.

They are connected together using a standard 15-conductors flat cable directly soldered on them.

Core board design:
* [Full schematics](), as a PDF
* [PCB layout preview](), as a PDF

Keybaord2 board design:
* [Full schematics](), as a PDF
* [PCB layout preview](), as a PDF

More details regarding the design choices and how the circuit works are given for specific parts of the circuit:
* [CPU pin assignments]()
* [Peripherals]()
* [Power supply]()

The complete Kicad design files and resulting gerbers can be found on the github repository.

