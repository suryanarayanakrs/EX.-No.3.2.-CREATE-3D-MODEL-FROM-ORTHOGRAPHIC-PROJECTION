# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:25.10.2026
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Run Autodesk Fusion 360 and create a fresh design file. In the Design workspace, keep the 
Solid tab active and check that the units are set to millimetres, as all the dimensions in the 
views are in mm.
2. Pick Create Sketch from the Solid tab and then choose the plane that suits the view to be 
drawn (for example, the Front plane for the front view). The plane sets the direction of 
sketching and extrusion, so it has to match the view.
3. Under the Sketch tab, use the Create menu (Line, Rectangle, Circle, Arc, Polygon, etc.) to 
draw the outline of the given view. Draw a line by clicking its first and last points, and 
drag the last point to turn the segment into an arc. For rectangles, select 2-Point, 3-Point or 
Center Rectangle and key in the width and height.


<img width="707" height="511" alt="img-000" src="https://github.com/user-attachments/assets/3cc14a2a-4a09-42dc-bd8e-feb06276d9e9" />



<img width="1055" height="475" alt="img-001" src="https://github.com/user-attachments/assets/eec9bce4-8691-4973-885b-01f07f73abfa" />



4. Clean up the outline using the Modify menu (Trim, Extend, Break, Fillet, Offset, 
Move/Copy). With Trim (T), hover over the extra segment to see the preview and click it 
to cut it back to the nearest intersection. Fillet rounds the corners, while Mirror and 
Move/Copy duplicate or reposition features.

<img width="633" height="343" alt="img-002" src="https://github.com/user-attachments/assets/5f7e3c19-2257-4de5-b1d7-50d5ef0918cf" />


5. From the Constraints menu, add Coincident, Tangent, Horizontal/Vertical, Equal and 
Concentric constraints to hold the elements together as in the view. Then press D for 
Sketch Dimension and enter the values from the orthographic projection until the sketch is 
fully defined.


<img width="667" height="488" alt="img-003" src="https://github.com/user-attachments/assets/075b6667-783a-46da-87fa-fb82b3ed1291" />


6. Go to Inspect > Measure and verify the sketch sizes. Check them against the projection 
and fix any value that does not match before moving to the next operation.


<img width="413" height="519" alt="img-004" src="https://github.com/user-attachments/assets/4121f104-a3b5-4627-8560-353725ed4483" />



7. Click Finish Sketch at the right end of the toolbar to leave sketch mode. The finished 
sketch is saved under Sketches in the Browser and is ready to be used in 3D commands.


<img width="669" height="238" alt="img-005" src="https://github.com/user-attachments/assets/d3b9b670-fca2-44a9-b934-667aac548bbe" />



9. Choose Create > Extrude (E) on the Solid tab. Select the closed profile, give the depth read 
from the other views, set the direction, and pick New Body, Join or Cut as the operation. 
Click OK to turn the flat sketch into a solid.


<img width="646" height="686" alt="img-006" src="https://github.com/user-attachments/assets/11f159c6-e70a-47d0-bc63-0463463d0a15" />



10. Use the Modify menu (Press Pull, Fillet, Chamfer, Shell, Combine, etc.) to change faces, 
round the edges and add or take away material. Keep repeating sketch and extrude for the 
remaining features until the solid matches every view.


<img width="406" height="652" alt="img-007" src="https://github.com/user-attachments/assets/37101b83-3b4f-4e41-874f-268edbdc0c37" />


## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198823540-38a1b79a-1f68-4876-add9-adf59b98b386.png)

## OUTPUT:


<img width="1103" height="777" alt="img-008" src="https://github.com/user-attachments/assets/5c4ece47-64d5-45f1-897b-4b3471f3ffe1" />


## RESULT:
Thus, 3D model is created from orthographic projection.



