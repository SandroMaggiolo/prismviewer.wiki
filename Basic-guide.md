This is a quick-guide to use the library and create 3D-charts. We will explain the functions to use:

* createChart(canvasClass, backgroundColor, XAxisLength, YAxisLength, ZAxisLength, farness)
> canvasClass -> The name of the canvas [string]

> backgroundColor -> The color of the background [RGB color]

> XAxisLength -> The length of the X axis [Integer]

> YAxisLength -> The length of the X axis [Integer]

> ZAxisLength -> The length of the X axis [Integer]

> farness -> The farness of the camera [Float]

* createWalls(wallColor)
> wallColor -> The color of the walls [RGB color]

* deleteWalls()

* createGrid(Xsegments, Ysegments, Zsegments, gridColorInput)
> Xsegments-> Number of segments of the axis [Integer]

> Ysegments-> Number of segments of the axis [Integer]

> Zsegments-> Number of segments of the axis [Integer]

> gridColor-> Color of the grid [RGB color]

* deleteGrid()

* createFrame(frameColorInput, XframeColor, YframeColor, ZframeColor)
> frameColor-> Color of the frames of the box [RGB color]

> XframeColor-> Color of the frame on the X axis [RGB color]

> YframeColor-> Color of the frame on the Y axis [RGB color]

> ZframeColor-> Color of the frame on the Z axis [RGB color]

* deleteFrame()

* activateControls()

* deactivateControls()
 
* loadInfo(info, dimension, Xname, Yname, Zname, pointColorInput, pointSize, selectionColorInput)
> info-> Info to be shown. Must be a json [Json]

> dimension-> dimension of the chart: 2 or 3 [Integer]

> Xname-> Name of the X axis as it appears on the Json [String]

> Yname-> Name of the Y axis as it appears on the Json [String]

> Zname-> Name of the Z axis as it appears on the Json [String]

> pointColor-> Color of the points [RGB color]

> pointSize-> Size of the points [Integer]

> selectionColor-> Color of the points when selected [RGB color]

* addAxisSliders()

* deleteAxisSliders()

* createLabels(xLabelName, yLabelName, zLabelName)
> xLabelName-> Display name on the lable [String]

> yLabelName-> Display name on the lable [String]

> zLabelName-> Display name on the lable [String]

* deleteLabels()

* enableLegend(size, color)
> size-> Size of the legend [Integer]

> color-> Color of the legend [RGB Color]
