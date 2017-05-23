Schematics for current and previous revisions of the board can be found in the [docs folder](https://github.com/irwineffect/pic32devbrd/tree/master/docs) of the repository.

You can order the latest rev of the board on [OSHPark](https://oshpark.com/profiles/IrwinJ).

## Known Issues:
### Rev B
- Tx and Rx LED silkscreen labels are relative to the FTDI chip instead of the microcontroller (i.e., Rx flashes when the microcontroller transmits)
- Due to a silicon bug on the microcontroller, pin RB5 can not be used when using I<sup>2</sup>C channel 2, therefore the indicator LED will not work when using I<sup>2</sup>C channel 2.

### Rev A
- USB-UART chip does not work because USB D+ and D- lines are swapped
