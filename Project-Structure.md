# Structure of CRobotSim
The building blocks of CRobotSim are custom C structs.

There are two main categories of structs:
1. Graphics related structs
2. Geometry related structs

## Graphics related structs
1. [Bitmap File Header](https://docs.microsoft.com/en-us/windows/win32/api/wingdi/ns-wingdi-bitmapfileheader) <br>

1. [Bitmap Info Header](https://docs.microsoft.com/en-us/windows/win32/api/wingdi/ns-wingdi-bitmapinfo) <br>

1. colour_bgr
   * uint8 blue
   * uint8 green
   * uint8 red
1. bitmap
   * int width
   * int height
   * [array] colour_bgr data
1. pixel
   * int32 x
   * int32 y
1. vector_xy_i32 (a dynamic array of pixel)

## Geometry related structs
Here, the euclidean structures are built hierarchically <br>
1. point
   * double x
   * double y
1. line
   * point start
   * point end
1. polygon
   * int numEdges
   * [array] line edges
   * point rotationPoint
1. pose2d
   * double x_position
   * double y_position
   * double angleInRad
1. direction_vector
   * double x_component
   * double y_component
1. vector_xy (a dynamic array of point)
   