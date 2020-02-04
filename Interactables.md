### What you need to know to make an interactable:
* GameObject with a collider as trigger for range of interaction with the interactable  
<img width="483" alt="Screen Shot 2020-01-31 at 5 56 35 PM" src="https://user-images.githubusercontent.com/28247345/73580628-3841cf00-4454-11ea-84a4-87ed3a3c6e23.png">  

* Create a child object that has another collider as the shape of the interactable (not trigger)  
<img width="238" alt="Screen Shot 2020-01-31 at 5 57 30 PM" src="https://user-images.githubusercontent.com/28247345/73580676-6a533100-4454-11ea-8ae6-f228d0b94d03.png">  

* Go into Assets/Prefabs and drag the InteractableBox prefab to make it a child of your interactable. This is needed for the interactable text to appear once you enter the trigger collider of the interactable. You would probably have to reposition (Pos X, Pos Y, Pos Z) where the text appears based on the interactable.  
<img width="1019" alt="Screen Shot 2020-01-31 at 6 10 59 PM" src="https://user-images.githubusercontent.com/28247345/73580897-5b20b300-4455-11ea-956e-1ef2d2e24e01.png">

* Attach an interactable script to your game object. Your interactable script should inherit from `Interactable.cs` and override `OnInteract()`. Make sure `OnInteractEnd?.Invoke(this);` is in your override function or just call base.OnInteract() as this is needed to signal subscribers that this interactable has been interacted with. 

* Attach the canvas animator and canvas rect transform to the script of your interactable 
<img width="314" alt="Screen Shot 2020-02-02 at 11 29 55 AM" src="https://user-images.githubusercontent.com/28247345/73611415-a8189c80-45af-11ea-90be-e3b3570518c6.png">


* `Interactable.cs` handles: 

  * Showing/Hiding of the Interact UI
  * Triggering `OnInteract()` when player is in proximity and presses interact button
  * Having the player face toward the interactable
    * Coroutine `RotateAnimation` can be used for other objects as well (NPCs)
