```
12 hwords minimum

    FEFE - Start Signal
Header:
    SSFF - FF = Frame Counter
           SS = Receiver Success (bit0 = Master, bit1 = Slave)
    XXXX - NOT(16-bit Checksum + 0xC)
Data (16 bytes):
    CCCC - Command
    DDDD - Data (usually Data Size)
    DDDD - Data
    DDDD - Data
    DDDD - Data
    DDDD - Data
    DDDD - Data
    DDDD - Data
Padding:
    0000 - Padding
    0000 - Padding

Command List:
Parent (Game):
XX01 - Ask e-Reader presence
0002 - Prepare to send level
XX03 - Asking for portion XX of Level Data

Child (e-Reader):
0005 - Acknowledge Presence
0006 - Acknowledge Presence (Ready?)
XX07 - Send Data
XX08 - Send Data (Last Packet) (or Done?)
       <Data Size>
       <Data>
       0000
       0000```