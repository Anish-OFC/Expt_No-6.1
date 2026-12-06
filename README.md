# AIM:
To sketch the given drawing with dimensions using fusion 360 tool.

# REQUIREMENTS:
- Autodesk fusion 360
- Windows 10
- 16GB of RAM (integrated graphics recommend 2 GB or more)
- 2.5 Mbps or faster download; 500 Kbps or faster upload

# PROCEDURE:

1. First, click on Document Settings and convert the design from Part Design to Hybrid Design so you can create components.

   ![Procedure screenshot 1](assets/procedure-step-01.png)

   ![Procedure screenshot 2](assets/procedure-step-02.png)



2. Create a new sketch on the XY plane, draw an octagonal base with a top horizontal edge of 15.98 mm, bottom horizontal edge of 22.00 mm, left and right vertical edges of 30.30 mm, top slanting edges of 18.85 mm, bottom slanting edges of 20.00 mm, top vertical offset of 14.10 mm, and bottom vertical offset of 17.60 mm. Create six small circles, each with a diameter of 3.00 mm. Position the top two circles 2.75 mm from the vertical centreline and 14.00 mm from the top edge, the middle two circles 7.00 mm from the respective side edges and 10.30 mm from the upper corners, and the bottom two circles 5.00 mm from the bottom edge. Finally, create one large circle with a diameter of 17.00 mm, positioned 13.00 mm from the right vertical edge.

   ![Procedure screenshot 3](assets/procedure-step-03.png)


3. Finish the sketch and extrude it by 3 mm. Change the operation to New Component, name the component Base, and apply a red appearance.

   ![Procedure screenshot 4](assets/procedure-step-04.png)


4. Hide the Base component. Go to Utilities → Add-Ins → Scripts, select Spur Gear, and enter the following dimensions: Gear Module – 1.125 mm, Gear Thickness – 3 mm, Root Fillet Radius – 0.1 mm, and Hole Diameter – 3 mm.

   ![Procedure screenshot 5](assets/procedure-step-05.png)

   ![Procedure screenshot 6](assets/procedure-step-06.png)



5. Create a new sketch on the spur gear. Draw a centre-to-centre slot with a length of 31 mm and a circle diameter of 8 mm. Also, create a small circle with a diameter of 3 mm at the other end of the slot.

   ![Procedure screenshot 7](assets/procedure-step-07.png)


6. Finish the sketch and extrude it by 3 mm. Change the operation to Join.

   ![Procedure screenshot 8](assets/procedure-step-08.png)


7. Change the appearance of the spur gear to green. Select the Move/Copy option and rotate the spur gear by 90 degrees so that it lies on the XY plane.

   ![Procedure screenshot 9](assets/procedure-step-09.png)


8. Hide the components, create a new sketch, and draw a rod-like structure with an inner diameter of 3 mm, an outer diameter of 7 mm, and a length of 31 mm.

   ![Procedure screenshot 10](assets/procedure-step-10.png)


9. Extrude the rod by 3 mm. Change the operation to New Component and apply a blue appearance.

   ![Procedure screenshot 11](assets/procedure-step-11.png)


10. Hide the rod component. Create a new sketch and draw a clamp-like structure with suitable dimensions.

   ![Procedure screenshot 12](assets/procedure-step-12.png)


11. Finish the sketch and apply a yellow appearance to the clamp.

   ![Procedure screenshot 13](assets/procedure-step-13.png)


12. Copy all the components except the Base by right-clicking each respective component and selecting Copy and Paste to create a second copy of each component.

   ![Procedure screenshot 14](assets/procedure-step-14.png)


13. Go to Assemble → Joint and join all the components to the Base one by one. Change the joint type to Revolute to allow the components to rotate.

   ![Procedure screenshot 15](assets/procedure-step-15.png)


# SKETCHES:

   ![Fusion 360 model view](assets/fusion-model-view.png)


# OUTPUT:

   ![Ex 6.1 drawing sheet](assets/ex-6.1-output.png)


   ![Ex 6.1 drawing title block](assets/ex-6.1-titleblock.png)


# RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done.

