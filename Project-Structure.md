# Structure of CRobotSim
The building blocks of CRobotSim are custom C structs.

There are two main categories of structs:
1. Graphics related structs
2. Geometry & Physics related structs

## Graphics related structs
1. [Bitmap File Header](https://docs.microsoft.com/en-us/windows/win32/api/wingdi/ns-wingdi-tagbitmapfileheader) <br>

1. [Bitmap Info Header](https://docs.microsoft.com/en-us/windows/win32/api/wingdi/ns-wingdi-tagbitmapinfoheader) <br>

1. colour_bgr
   * uint8 blue
   * uint8 green
   * uint8 red
1. bitmap
   * int width
   * int height
   * [array] colour_bgr data