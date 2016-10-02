## Links
http://answers.unity3d.com/questions/47826/best-way-to-send-variablesdata-to-other-scripts.html
## Problem
How are two objects able to communicate in unity?
## Solution
1. Create two gameobjects with two separate scripts attached to them
2. The Caller<br/>
   - He has to have a reference to the receiver, similar to this: `public GameObject otherObject;`<br/>
   - When we declared the variable, we are able to simply attach the receiver-gamobject to it via unity. To do so, click on the Caller. Now you should see the variable on the right hand side. Click on the little symbol and choose the receiver-gameobject.<br/>
   - now you can send messages with or without parameters like this: `otherObject.SendMessage ("ichRufeDich");` or this: `otherObject.SendMessage ("ichRufeDichMitParam", true);` (with true as the parameter).
3. The Receiver<br/>
   - On the receiving end of this call we just have to create a method called like the string passed to the SendMessage-Method.: `public void ichRufeDich()` or `public void ichRufeDichMitParam(bool param)`