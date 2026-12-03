# Driver.js Element Highlighter

The elements are grouped in a way that you can find it within the website itself. So, if you are looking for the Create Line button, it would be grouped under the Basic Tools Group.

The basic structure of most of the elements is as follows:

**data-tour='xy-name'**

Where xy is for the type of element it is with the following types:
* ta = The different tabs within the site.
* gr = The groups that hold all of the buttons
* bu = The buttons that usually activiate a different tool.

When making new HTML elements, ensure to add that data-tour attribute to it so that you may easily refer to it on driver.js

The table below holds all of the elements and their respective attributes that are callable by driver.js.
(Groups will be highlighted to help separate)
| Element Name                | Attribute                          |
| --------------------------- | ---------------------------------- |
| Sphere Canvas               | #sphereContainer                   |
| Tools Tab                   | data-tour='ta-tools'               |
| **Basic Tools Group**           | data-tour='gr-BasicTools'          |
| Create Point                | data-tour='bu-point'               |
| Create Line                 | data-tour='bu-line'                |
| Create Line Segment Button  | data-tour='bu-segment'             |
| Create Circle Button        | data-tour='bu-circle'              |
| Text Button                 | data-tour='bu-text'                |
| **Edit Tools Group**            | data-tour='gr-EditTools'           |
| Select Objects Button       | data-tour='bu-select'              |
| Delete Button               | data-tour='bu-delete'              |
| **Display Tools Group**         | data-tour='gr-DisplayTools'        |
| Hide Objects                | data-tour='bu-hide'                |
| Toggle Label Display        | data-tour='bu-toggleLabelDisplay'  |
| Move Objects                | data-tour='bu-move'                |
| Rotate Sphere               | data-tour='bu-rotate'              |
| Zoom In/Pan                 | data-tour='bu-zoomIn'              |
| Zoom Out/Pan                | data-tour='bu-zoomOut'             |
| Zoom Fit                    | data-tour='bu-zoomFit'             |
| **onstruction Tools Group**    | data-tour='gr-ConstructionTools'   |
| Antipodal Point             | data-tour='bu-antipodalPoint'      |
| Polar                       | data-tour='bu-polar'               |
| Midpoint                    | data-tour='bu-midpoint'            |
| Angle Bisector              | data-tour='bu-angleBisector'       |
| Tangents                    | data-tour='bu-tangent'             |
| Perpendicular               | data-tour='bu-perpendicular'       |
| Intersection Point          | data-tour='bu-intersection'        |
| Point On Object             | data-tour='bu-pointOnObject'       |
| **Measurement Tools**           | data-tour='gr-MeasurementTools'    |
| Measure Angle               | data-tour='bu-angle'               |
| Point Distance              | data-tour='bu-pointDistance'       |
| Line Segment Length         | data-tour='bu-segmentLength'       |
| Coordinates                 | data-tour='bu-coordinate'          |
| Create Triangle             | data-tour='bu-measureTriangle'     |
| Create Polygon              | data-tour='bu-measurePolygon'      |
| **Conic Tools**                 | data-tour='gr-ConicTools'          |
| Ellipse                     | data-tour='bu-ellipse'             |
| **Advanced Tools**              | data-tour='gr-AdvancedTools'       |
| Three Point Circle          | data-tour='bu-threePointCircle'    |
| N-Sect Segment              | data-tour='bu-nSectPoint'          |
| N-Sect Angle                | data-tour='bu-nSectLine'           |
| **Measured Objects**            | data-tour='gr-MeasuredObjectTools' |
| Measured Circle             | data-tour='bu-measuredCircle'      |
| Objects Tab                 | data-tour='ta-obj'                 |
| **Expression**                  | data-tour='gr-expression'          |  |
| Construction Tab            | data-tour='ta-construction'        |
| Public Constructions        | data-tour='bu-publicConstructions' |