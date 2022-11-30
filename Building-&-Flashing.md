# BK7231T

For Info see [BK7231T](https://github.com/openshwprojects/OpenBK7231T_App/wiki/BK7231T)
 
# BK7231N

## Building

Same as for BK7231T, but use BK7231N SDK and you also might need to rename project directory from OpenBK7231T_App to OpenBK7231N_App:
https://github.com/openshwprojects/OpenBK7231N

# Flashing

> <h2>⚠️Warning</h2>
> BKwriter 1.60 doesn't work for BK7231N for me, in BK7231 mode it errors with "invalid CRC" and in BK7231N mode it fails to unprotect the device.
For BK7231N, one should use:
  
https://github.com/OpenBekenIOT/hid_download_py
  
Flash BK7231N QIO binary, like that:
  
`python uartprogram W:\GIT\OpenBK7231N\apps\OpenBK7231N_App\output\1.0.0\OpenBK7231N_app_QIO_1.0.0.bin --unprotect -d com10 -w --startaddr 0x0`
  
  Remember - QIO binary with --unprotect and --startaddr 0x0, this is for N chip, not for T.
 
You can see an example of detailed teardown and BK7231N flashing here: https://www.elektroda.com/rtvforum/topic3874289.html

# XR809 

For Info see [XR809](https://github.com/openshwprojects/OpenBK7231T_App/wiki/XR809)

# Building and flashing for BL602

Follow the BL602 guide:
https://www.elektroda.com/rtvforum/topic3889041.html
  
# Building for W800/W801

For Info see [W100/W101](https://github.com/openshwprojects/OpenBK7231T_App/wiki/W800-W801)