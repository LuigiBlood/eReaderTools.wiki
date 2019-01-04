```
12 hwords minimum

FEFE - Start Signal
XXXX - Sync
XXXX - Sync Complement
SSSS - Status

Parent (Game)
XX01 - Ask e-Reader presence
0002 - Prepare to send level
XX03 - Asking for portion XX of Level Data

Child (e-Reader)
0005 - Acknowledge Presence
0006 - Acknowledge Presence (Ready?)
XX07 - Send Data
XX08 - Send Data (Last Packet) (or Done?)
       <Data Size>
       <Data>
       0000
       0000```