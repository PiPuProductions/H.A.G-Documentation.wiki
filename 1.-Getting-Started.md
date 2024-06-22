# 1. Preparing your model file

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/fe4005f2-edfd-4ce1-81ad-4796830e9990)

In your model file, I recommend organizing all your model files under;
a. A single rotation deformer
b. All params in folders
c. All model "parts" in a single folder

This will help you stay organized and make removing any guide files much easier.

I also recommend adding an empty parameter folder for all the guide Parameters and and empty "Parts" folder to which we will copy the guide

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/3e800f61-18a4-43ee-8e3d-e562be3f5056)

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/2364075a-b9d5-4c04-bfd7-71dfedde9032)

Change the color of the folder to make sure it remains super visible and easy to find.

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/8e71e601-d0d6-4508-8b1f-a9ecdbf0ceb2)


# 2. Copying the Guide

## a. Select the Guide

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/b6a39bf1-b9ac-4085-9417-5a6a81e85c03)

In the guide file,
Select ALL guide parts using the parent folder. It may take a minute depending on how powerful your PC is. 

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/5b4c55e0-dcfa-4ebd-b3f1-67277316ba83)


## b. Copy and Paste

Hit Control + C to copy everything you've selected.

Select the empty Parts folder you created earlier in your model file, and hit Control + V, pasting the guide.

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/2fbe4d78-b272-477c-a87d-1c7ccb0d6722)

All the guide files will stay in the parts folder you created, keeping things nice and organized.

## c. Organize the Parameters

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/80972644-fe62-4f28-990e-3a8f419fab45)

There are a number of guide parameters, I recommend leaving everything below the "Guide Angle" parameters in another folder so they don't get crowded off your screen. You can reference the guide file's organization when managing your parameters as well.

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/1d8d7ccc-243b-4d33-a12b-a7882938936c)
 

## d. Close the Guide file

Now that you've copied the file, there's no reason to keep the original guide file open. Don't save any changes

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/b1f5aac9-2f3c-4148-bfaa-e7d68f536d66)


# 3. Adjusting the H.A.G. to your model

Live2D Automatically creates a deformer to adjust the position of the copied files

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/d9c5e2d2-eb0e-4f76-a903-031045aed284)

## a. Line up the neck

The deformer of position adjusting is located where the neck joint should be; this is where the head rotates around.
Usually, this is just above or on the lip-line.

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/d6134dcf-7ccc-46bc-98ba-a388e9dd8122)

## b. Scale the head

Using the circle around the position adjustment deformer, scale the head only to match the horizontal width of your model, we'll adjust the chin and the top of the head later.
**Do not move the head position adjuster down to make it match**

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/3a607713-f08b-4ee8-b5c8-66da7ede9a45)

## c. Adjust color for optimal contrast

By changing the multiply color to black, you can choose any color for the guide by changing the screen color for optimal contrast if it's difficult to see the guide over your art.

You can also change the opacity here if you'd like it to be less visible.

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/b67b0c22-30a6-416d-89df-4e4701a80a90)

## d. Matching the model art

### i. Adjusting the overall head shape

**Only make these edits when the Guide Angles are all set to 0, don't change things when the head is angled or you'll have lots of issues**
Find the "Guide_Shape_Everything" parameter and select using the rightmost menu. Don't change the parameter value, it's fine to edit the default shape. The additional key at the "1" value can be used to reset the deformer if you ever need.

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/e035a2d7-600f-4a10-8c9e-806e27978e3f)

This will select all the deformers necessary to move/scale the entire guide. It's recommended to make larger edits, such as matching the head shape, eyebrows, nose, and lip height.

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/d983eeb8-e17c-4783-b62b-59417d37122f)

![Guide_Shape_Everything](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/e6f4b260-4066-43d9-8221-27421846f49f)

### ii. Adjusting the shape details

The additonal Guide_Shape parameters select different individual parts.

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/83e70fef-9fcd-4e3e-8353-9f6fde26cfc5)

The topmost parameter of each section of the face is generally a parent to the lower settings, so it's recommended to fit the Guide to your model by going down the parameter list, as if you edit the lower eyelid and then try edit the overall eye shape, you'll end up moving parts you've already set.
The closer you match the guide to your art, the easier the guide will be to use correctly.

![Match Art](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/86531964-ba4e-4348-bf71-3f1171f45f34)

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/a99b412e-f7bb-4161-8aad-4f99f0e8baaf)

### iii. Choosing rotation range and options

Once you've got your guide lined up, it's time to choose how far you want the head to rotate, and what rotation options you want to use.
Specific details and examples on the rotation options can be found in the [Angle Options overview page](https://github.com/PiPuProductions/H.A.G-Documentation/wiki/Parameter-Feature-Breakdown#guide_angleoptions).

**Beware of using the TriAngle option. It will take three times as long as rigging a regular head, if you are lucky. Even with the guide, it's still pain.**

When choosing the angle limits it's important to consider the art you're working with. As a General rule, the nose should **never** overlap itself and the nose bridge/eyebrows should never overlap the eyes for standard art

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/3b66fff6-4487-46a2-83ce-cfc4d2514117)

Another thing to consider is your hair art and how stretched it will have to be, the render order/clipping options required to rotate it with the head.

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/0a198ae4-20ce-4ef3-9ad8-c7ffb8528970)

Make sure to choose a range you know you can actually rig for with the assets you have.

General recommendation for most standard model art is a maximum of 20-30 degrees on X and 15-20 degrees on Y.

Once you've chosen your range, edit the guide angle parameter and change the minimum and maximum.

![LimitAngle](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/2c464af7-f7c5-421a-a69a-80ed7591eaff)

You can also match the guide to non-symmetrical models by changing the "default" value from 0. It's difficult to match features in this case, but it's still not recommended to edit the guide shapes while the value isn't 0.


### iv. Adjusting Depth

The individual effects of the depth options can be found in the [Depth Options Breakdown](https://github.com/PiPuProductions/H.A.G-Documentation/wiki/Parameter-Feature-Breakdown#guide_depthoptions).

You can do this step before or after limiting the angles, it's easier to see the effects when the head is fully turned to 90 degrees, but since you'll be rigging in the limited range it's helpful to do this step after limiting the angle as it will be more accurate.

In order to change the depth, you'll need to edit the parameter and replace the default with the value you want. 
 
![DepthDefaults](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/5dbfc5e1-d509-4744-8799-5ca954ad2555)

# Rigging

Rigging is as simple as lining up your model art with the guide on the angles now!

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/7b256ae8-d7f8-4d4e-8ea4-9563119fba5b)

I recommend adding keys to the Guide Angle X/Y rather than using the standard angle parameters, as this will ensure the guide and your model move at the same time. It makes rigging a lot simpler.

Simply turn off the guide's visibility to see how the model is looking if it's in the way.

![image](https://github.com/PiPuProductions/H.A.G-Documentation/assets/132526451/d246e93e-5cf6-498d-a5ab-ef0990fe5388)

# Teeth Note

I'm including this note here as by default the teeth are turned off;

Once you get to rigging the mouth/teeth angles, set the "Guide_TeethToggle" parameter's default to .5.  Make sure the teeth line up with your model's teeth by using the shape settings for the teeth, and make any depth adjustments as you did for the rest of the face. 


