Welcome to the PostUpsTools wiki!

## Current Toolfunctions:

**ResetUI**: 
> Function to Resolve UI Bugs that may currecntly Exist Fast Rendering: Increases UI Update Rate of Unity to make it Fluig (Uses Cooroutine Loop for Repaint(); calls)

**Choose Filedirectory**: 
> Allows for Saving Animations into a Choosen Folder Path: has to be relative to the Project!

**Custom Filename_OPT**: 
> Replaces the String for the Gameobjects Name to a Choosen one. Example: MyCube_On.anim Custom Filename: will show up when toggle is enabled

**Controller Gameobject**: 
> Object that Holds the Controller, the Tool will work in this space! (Causes Errormessages (NullReference) can be ignored) **Target Object**: Object where Animations will be applied on

## Quick Animations:

![Toggletool](https://user-images.githubusercontent.com/93488236/219905831-5e3f1d23-7fbe-4797-81aa-68c45b08acac.gif)

**Create Toggle Animations**: 
> Will create on and off toggle animations and add them with a new parameter to the Animator

**Create Linear Audio Volume**: 
> Creates Curve for Audio Volume that goes from 0 to 1

**Create Hue Curve (Color+Emission)**: 
> Uses RGB Values to create a Curve, the tool will be later modified so Parameter Type can be pasted into it





## Animator Tools

![Transitiontool](https://user-images.githubusercontent.com/93488236/219905838-c059e404-a1bc-4b60-a222-21e915c36765.gif)

**Rebind Destination**: 
> Will move the Destination of the current selected Transition to the next selected State.

**Rebind Source**: 
> Will duplicate the Transition with the source State changed to the next selected State

**Absolute Animations**: 
> Tools for Creating Constant animations for: All Transforms, Transforms Individually, Volume, Particle Emission, SelfActive

**Transitions Parser (Experimental)**: 
> Creates Transitions based on Text Input

**Transistion Utilitys**: 
> Can copy Transitions of a Selected Transitions into a Cache where transistions and conditions can be edited, no need for switchting the window all the time

## Copytool

![Copytool](https://user-images.githubusercontent.com/93488236/219905847-48b6781d-e72a-49fd-a9e7-9515c79bac03.gif)

**Checkbox:** Only Selected will be Pasted Circle Button: 
> Will Select the Transistion and Deselect all others Paste: Pastes the Transition on top of the Current Selection X: Deletes Transition from Cache

**Condition**: 
> First Button with Parameter: can be clicked for Larger parameter Selection Type: Shows which type the Parameter is Dropdown: Avaiable Modes for the Transition Dropdown/Textbow: Shows the Threshhold for the Transition and allows for Edit, either Int: 2 or float 5,2 X: Removes Conditions +: Adds Condition if no Parameters are existing a Dummy will be created

**Add Selected as Reversed Transitions**: 
> Will create the counterpart of the Selected Transitions, and Select those Exclusively

**Add Transitions**: 
> Will add a Transitions with a Condition, if no Parameters are existing a Dummy will be created

**Copy Overwrite**: 
> Will Overwrite the Cached Transitions with the Selected one in the Animator

**Paste Selected**: 
> Will Paste all transitions with the Checkbox checked

**Overwrite All**: 
> Will Overwrite the Transitions of the Currently Selected Transistion will all included that are under it with the Cached Transitions Will cause the UI to load a Moment, Click arround to fix issues

**Copy Add to Cache**: 
> Copy the Selected Transition in the Animator and add them ontop of existing Transitions in the Cache

**Important Notes for Batchconnecting**
> Typing a number into the appering boxes when clicking Batchconnect, will increment the parameter threshhold  that they are attatched to
so if a number 1 is added to the box, with each batchconnect the threshhold of the parameter will increase by the number

> for booleans there will be a Checkbox, if checked, the boolean will flip to true/false with each batchconnection

**Batchconnect Fan**: 
> Connects all coming selected states with the current selected state (Reverse Inverts the Transition Direction)
  How to Use: 
  1. Select a Starting State
  2. Click the Batchconnect Fan/Reverse Button
  3. Set the Iteration Settings
  4. Click on states that your want to connect to/from
  5. Click Finish

![Batchfan](https://user-images.githubusercontent.com/93488236/219905899-a3afbe25-548f-4605-a2fa-6bee4119d5af.gif)


**Batchconnect Strip**: 
> Connects all states the with lastes selected state (Reverse Inverts the Transition Direction)
  How to Use: 
  1. Select a Starting State
  2. Click the Batchconnect Strip/Reverse Button
  3. Set the Iteration Settings
  4. Click on as many States as you want to connect
  5. Click Finish

![Batchstrip](https://user-images.githubusercontent.com/93488236/219905904-3db15bb5-5f18-4100-aa27-eae5a1083f31.gif)

**Batchconnect Net**: 
> Connects all States with all states based on their order you Selected them
  How to Use: 
  1. Select a Starting State
  2. Click the Batch Net Button
  3. Set the Iteration Settings
  4. Click through all additional States that should be connected
  5. Click Finish

![batchconnect net](https://user-images.githubusercontent.com/93488236/220778089-ecc331ea-223c-45b0-b2e0-cc39c802b0c6.gif)

**Batchconnect Matrix**: 
> Connects all States with all states based on their order you Selected them
  How to Use: 
  1. Select a Starting State
  2. Click the Batch Matrix Button
  3. Set the Iteration Settings
  4. Click through all additional States that should be part of the first Group
  5. Click through all additional States that should be part of the second Group
  6. Click Finish

![batchconnectmatrix](https://user-images.githubusercontent.com/93488236/220778098-0c26f281-ca93-4e03-9ff4-2e503fa9ae65.gif)

> (Functions like upcounting variables will be added when the tool is merges with the Custom Inspector that is in Developement)


