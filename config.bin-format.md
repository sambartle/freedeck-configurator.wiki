First 16 Bytes  - Header  
  Byte 0 - Width  
  Byte 1 - Height  
  Byte 2 - Offset to Button Images (Equivalent to (Button Count + 1-header)*16)  
  
16 Bytes per Button - Commands (First 8 Bytes Short Press, Second 8 Bytes Long Press)  
  Byte 0 - Type (00 = SendKeys, 01 = Change Page, 02=Null, 03=Special Keys)  
  Byte 1..7   
    Type 00 - Up to 7 Hex Keycodes (from Keys.ts EKeys Enum)  
    Type 01 - Page Identifier  
    Type 02 - Unused  
    Type 03 - 1 Hex Keycode (from Keys.ts EMediaKeys Enum)  
  Byte 8 - Type  
  Byte 9..15 - (00 = SendKeys, 01 = Change Page, 02=Null, 03=Special Keys)  
    Type 00 - Up to 7 Hex Keycodes (from Keys.ts EKeys Enum)  
    Type 01 - Page Identifier  
    Type 02 - Unused  
    Type 03 - 1 Hex Keycode (from Keys.ts EMediaKeys Enum)  
  
