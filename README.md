# EX No.5.1.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
## PROCEDURE:
1. Launch Autodesk Fusion 360 and start a fresh design file. Change the document units to millimetres (mm).
2. Click **Create Sketch** and pick the XY plane (top view), on which the outline of the base flange will be drawn.
3. Go to **Create → Slot → Center to Center Slot** and draw a slot whose two centres lie on the X-axis. Using **Create → Sketch Dimension**, fix the centre-to-centre distance at 100 mm and the diameter of the rounded ends at Ø76 mm. Check that the shape is symmetrical about both its horizontal and vertical centre axes.

    <img width="740" height="448" alt="Screenshot 2026-12-04 184518" src="https://github.com/user-attachments/assets/56da12cb-b2f6-4c40-b6ec-1213b87538b4" />
4. End the sketch with **Finish Sketch**. Open **Create → Extrude**, choose the profile while leaving out the circles, and give it a height of 15 mm. Press **OK**, and the base flange is formed.

    <img width="415" height="465" alt="Screenshot 2026-12-04 184524" src="https://github.com/user-attachments/assets/3f3309d7-8682-404e-b1d9-adcaa13e5db4" />
    <img width="472" height="226" alt="Screenshot 2026-12-04 184537" src="https://github.com/user-attachments/assets/b18a7bd7-d7c3-4632-9fb6-407100f63d0f" />
5. Pick the upper face of the base flange and start a new sketch. With **Center Diameter Circle**, draw circles of Ø40 mm, Ø46 mm and Ø55 mm sharing the slot's centre. Draw a Ø24 mm circle at each of the side centres. Then use **Create → Line** to draw two lines along the X and Y axes and convert them into construction lines.
6. Draw a line running from the middle circle to the left-hand circle so that it only touches their edges and does not cut through them. Apply **Constraints → Tangent** by selecting the circle and the line.
7. Open **Create → Mirror**. Choose the tangent line as the object, and use the two construction lines as mirror lines.

    <img width="792" height="335" alt="Screenshot 2026-12-04 184544" src="https://github.com/user-attachments/assets/275e6b58-32e6-4c40-b188-f30421d177e7" />
    <img width="323" height="452" alt="Screenshot 2026-12-04 184549" src="https://github.com/user-attachments/assets/935e4942-c0fb-44af-93de-72b16f1a08ea" />
    <img width="477" height="412" alt="Screenshot 2026-12-04 184601" src="https://github.com/user-attachments/assets/9e539950-dcf5-46ce-8aab-a4512a5bb43a" />
    <img width="788" height="377" alt="Screenshot 2026-12-04 184608" src="https://github.com/user-attachments/assets/0fba736c-a918-46e9-abfd-7f09d300db8a" />
    <img width="500" height="311" alt="Screenshot 2026-12-04 184614" src="https://github.com/user-attachments/assets/c79e5d16-9569-4498-93dc-800ec4e2fa45" />
    <img width="460" height="258" alt="Screenshot 2026-12-04 184642" src="https://github.com/user-attachments/assets/e51dafc7-a11b-4a82-8f1e-55490abf74ab" />
8. Close the sketch using **Finish Sketch**. Run **Create → Extrude** on the circular profile with a distance of 40 mm, keep the operation as **Join**, and press **OK**.
9. Turn the model over, select the underside of the base slot and click **Create Sketch**.
10. Using **Create → Circle → Center Diameter Circle**, draw a Ø55 mm circle at the middle of the profile. Then, towards the top along the Y-axis, draw two concentric circles of Ø10 mm and Ø20 mm. With **Create → Sketch Dimension**, keep a vertical distance of 45 mm between the centre of the upper circles and the centre of the Ø55 mm circle.
11. Draw lines along the X and Y axes with **Create → Line** and turn them into construction lines. Next, draw a line that just grazes both the Ø55 mm circle and the Ø20 mm circle. Under **Constraints → Tangent**, select the line with each circle so that it becomes their common tangent.
12. Choose **Create → Mirror** and select the 20 mm circle, the 10 mm circle and the common tangent as objects. Mirroring them gives a rounded, diamond-shaped profile.

    <img width="737" height="387" alt="Screenshot 2026-12-04 184648" src="https://github.com/user-attachments/assets/1b073207-31d5-4e50-b5b3-1f80390f7684" />
13. Finish the sketch. Use **Create → Extrude** on the new profile, leaving out the 10 mm circle, and raise it by 25 mm with the operation set to **Join**. Then apply **Create → Fillet** to the end edges of this newly extruded body with a value of 12 mm.

    <img width="815" height="397" alt="Screenshot 2026-12-04 184654" src="https://github.com/user-attachments/assets/6431a4be-00c1-4cf1-a94b-86b66717d6cf" />
    <img width="642" height="467" alt="Screenshot 2026-12-04 184700" src="https://github.com/user-attachments/assets/66ae65a0-066c-4b55-9436-70335f1b72d7" />
14. Select the upper vertical diamond-shaped face and click **Create Sketch**. Using **Create → Circle → Center Diameter Circle**, draw a Ø55 mm circle at its centre. Finish the sketch, then extrude this circle 10 mm upwards using the **Join** operation.

    <img width="556" height="452" alt="Screenshot 2026-12-04 184707" src="https://github.com/user-attachments/assets/7153fe16-d45f-4467-87bc-547f5a6e992c" />
15. Start another sketch on the same face and draw a Ø40 mm circle at its centre. After finishing the sketch, select the Ø40 mm profile in **Create → Extrude**, set the operation to **Cut**, and drag it all the way down to make a through hole.
16. Select the upper circular face and go to **Construct → Offset Plane**. Enter a distance of -15 mm and press **OK** to create the plane. Name it P1.

    <img width="437" height="507" alt="Screenshot 2026-12-04 184713" src="https://github.com/user-attachments/assets/f61856fe-0ddc-4ac0-b36a-2058ff55ef78" />
    <img width="623" height="447" alt="Screenshot 2026-12-04 184719" src="https://github.com/user-attachments/assets/6a74b376-e8ae-4993-8610-b3d0ba0fc360" />
17. Pick plane P1 and click **Create Sketch**. At its centre, draw two concentric circles of Ø10 mm and Ø20 mm, then finish the sketch. In **Create → Extrude**, select only the ring between the two circles and extrude it by -15 mm.

    <img width="577" height="466" alt="Screenshot 2026-12-04 184724" src="https://github.com/user-attachments/assets/b0f78c6f-dce3-4176-a9a9-f190c25689d8" />
18. Select the small inner circular face and begin a sketch. Draw concentric circles of Ø20 mm and Ø40 mm at its centre. With **Create → Line**, form a rectangular shape spanning the gap from the 20 mm circle to the Ø40 mm circle. Trim away the extra portions on the circles so that a rectangular link remains between them.
19. Open **Create → Circular Pattern**, choose the two lines as objects and the circle's centre as the centre point, and set the quantity to 4. Finish the sketch. Then select all four rectangular regions in **Create → Extrude**, enter a distance of -5 mm to take them downwards, and press **OK**.

    <img width="571" height="435" alt="Screenshot 2026-12-04 184729" src="https://github.com/user-attachments/assets/cd5951d2-c302-41e3-be95-68e990bbafa9" />
20. Select the inner circle of the upper circular body, that is, the Ø40 mm one, and apply **Modify → Chamfer** with a size of 2 mm.

    <img width="677" height="405" alt="Screenshot 2026-12-04 184736" src="https://github.com/user-attachments/assets/183802cc-dbef-4c1d-a617-ba2780f7c094" />
21. Next, choose **Modify → Fillet**, pick the edges of the four-pot shaped structure and round them by 2 mm.

    <img width="752" height="276" alt="Screenshot 2026-12-04 184740" src="https://github.com/user-attachments/assets/f9ce98bc-0254-4a86-b8aa-96cd0522bc2f" />
22. Select the face shown in the figure and click **Create Sketch**. With the Ø12 mm circular hole as the centre, draw a Ø50 mm circle, and place a Ø20 mm circle on its circumference. Using **Create → Sketch Dimension**, set the vertical distance between the centres of the Ø20 mm and Ø50 mm circles to 20 mm. Draw one horizontal and one vertical line with **Create → Line** and make them construction lines. Lastly, trim off the Ø50 mm circle that was drawn first.
23. In **Create → Mirror**, select the Ø20 mm circle and mirror it downwards about the horizontal line. Then run **Create → Mirror** once more with both circles as objects and the vertical line as the mirror line, which copies them to the opposite side.

    <img width="670" height="370" alt="Screenshot 2026-12-04 184751" src="https://github.com/user-attachments/assets/0c4e9396-db88-4081-a298-67ea677090bf" />
    <img width="502" height="478" alt="Screenshot 2026-12-04 184745" src="https://github.com/user-attachments/assets/05c9ad71-0d1a-4b4f-bfd8-84162e75d82b" />
24. Finish the sketch. In **Create → Extrude**, select the four circles just made, choose **Cut**, and push them 2 mm down into the body.
25. Click on one of the newly cut circular faces and start a sketch. Draw a Ø10 mm circle at its centre, and do the same on the other three small circular faces. Finish the sketch, select all four 10 mm circles in **Create → Extrude**, set the operation to **Cut**, and drag downwards to open the holes.

    <img width="677" height="477" alt="Screenshot 2026-12-04 184802" src="https://github.com/user-attachments/assets/980afada-49bb-4335-a47b-9e90b711e92c" />
    <img width="695" height="461" alt="Screenshot 2026-12-04 184809" src="https://github.com/user-attachments/assets/fbc44324-6211-448e-97a5-c44cbb9c88eb" />
26. Start a sketch on the XZ plane and draw a sloping line joining the base slot to the upper slot. From the top point, draw a 2 mm horizontal line and close the shape to get a right-angled triangle. Finish the sketch, select the triangle in **Create → Extrude**, set the direction to **Symmetric** and the operation to **Join**, extrude by 4 mm and press **OK**.
27. Open **Create → Mirror** with the object type set to **Features**. Select the triangular slope as the object and the YZ plane as the mirror plane.

    <img width="572" height="456" alt="Screenshot 2026-12-04 184816" src="https://github.com/user-attachments/assets/d58da13a-3563-412a-9e17-5d927273409f" />
    <img width="742" height="466" alt="Screenshot 2026-12-04 184828" src="https://github.com/user-attachments/assets/732699c5-0492-4c78-9bbd-5e99c302c06e" />
28. Select the top diamond-shaped face and apply **Modify → Fillet** of 2 mm.

    <img width="770" height="382" alt="Screenshot 2026-12-04 184835" src="https://github.com/user-attachments/assets/b31edf03-9c0e-424a-bec9-5f6ab6416b90" />
29. Then use **Modify → Fillet** again on the edges around the profile, with a radius of 2 mm.

    <img width="762" height="336" alt="Screenshot 2026-12-04 184842" src="https://github.com/user-attachments/assets/126c4412-bbe7-4432-848d-ea0ecf7433ae" />
    <img width="750" height="312" alt="Screenshot 2026-12-04 184847" src="https://github.com/user-attachments/assets/614e0d9f-a0d2-42c1-9e89-636cce084026" />
30. In the timeline, pick Extrude2 and choose **Edit Feature**. Unselect the two circles there and extrude in the normal way by 40 mm.

    <img width="735" height="347" alt="Screenshot 2026-12-04 184857" src="https://github.com/user-attachments/assets/7bd012ad-4eeb-423d-8b5b-84776c91e23e" />
31. From the Sketches drop-down, switch Sketch 2 from hidden to visible. Select the most recently extruded face and click **Create Sketch**. Using **Create → Project / Include → Project**, pick the inner circle on both sides, then finish the sketch. Open **Create → Hole**, select the projected circle, enter a height of 30 mm and a width of 12 mm, and press **OK**. Repeat this on the other side.

    <img width="686" height="442" alt="Screenshot 2026-12-04 184904" src="https://github.com/user-attachments/assets/fc5d5ced-9cd8-4e97-ba2b-c9b64ed4c258" />
    <img width="478" height="425" alt="Screenshot 2026-12-04 184908" src="https://github.com/user-attachments/assets/d90e7b37-6952-43d3-bffe-70c1f2566220" />
32. Store the finished 3D model through **File → Save** under a suitable name.
33. To produce the engineering drawing of the finished model, go to **Design → Drawing → From Design**.
34. Select the required drawing standard, sheet size and orientation, and position the base view of the part on the sheet.
35. Using **Projected View**, click on the base view and set the front, top and side views in their proper places.
36. Select the base view (top view), choose **Create → Section View**, and mark the edge along which the section is to be taken. Add an isometric view in a free space on the sheet to show the completed 3D model.
37. Apply the **Dimension** tool to mark all the necessary dimensions and annotations.
38. Save the final engineering drawing.

## OUTPUT:
<img width="886" height="602" alt="Screenshot 2026-12-04 184929" src="https://github.com/user-attachments/assets/7f30954f-ac82-46ba-a229-06350fc87a92" />
<img width="613" height="586" alt="Screenshot 2026-12-04 184917" src="https://github.com/user-attachments/assets/d38c536d-dda7-4483-88cc-78aaad174b4d" />

## RESULT:
Thus, the given 3D model is converted into orthographic view.


