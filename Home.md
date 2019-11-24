# Welcome to the lldevcpu wiki!

## lldevcpu code examples

### UART code examples
Enable UART transmitter:
> ldi r0, #0x300000
> lsh r0, #8
> ldi r1, #0x8000
> st r0, r1 


