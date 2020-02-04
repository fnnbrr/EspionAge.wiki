### Scripts
   - TextSizer: for making sure the dialogue bubble is dynamic
   - Conversation: scriptable object that holds conversation scripts
   - SpeakerUI: script connected to player/NPC, so that positioning of the textbox is correct 
   - DialogueInteractable: script connected to NPC/interactable to trigger conversation 

(Could be possible to merge SpeakerUI with DialogueInteractable, but maybe it's better to keep the logic separate?)
### Prefabs
* SpeechBubble: holds the text, SpeakerUI and TextSizer scripts that allows the bubble to be dynamic and follow the player

### How to create a dialogue
1. Under `Assets/Dialogue/Conversation` right-click and Create > Conversation: 
![](https://user-images.githubusercontent.com/18709242/73760593-8fd58880-473b-11ea-9111-6b978bd1cfed.png)

2. Enter the number of lines that the script will have and for each line, enter the text and whether or not the character speaking is Birdie:
![](https://user-images.githubusercontent.com/18709242/73760597-9106b580-473b-11ea-8531-85c82c14f71b.png)

3. Under `Assets/Prefabs/Interactables/`, drag a `SpeechBubble` under Birdie's player as its **second child** and another `SpeechBubble` under the NPC or interactable object as its **second child**.
![](https://user-images.githubusercontent.com/18709242/73760606-919f4c00-473b-11ea-834d-9b6a462e89bf.png)

4. Under `Assets/Scripts/Interactables/Dialogue`, drag the `DialogueInteractable` script onto the NPC or interactable object: 
![](https://user-images.githubusercontent.com/18709242/73760607-92d07900-473b-11ea-9d46-237c55cda9ff.png)

5. Go back to `Assets/Dialogue/Conversation` and drag the conversation you created in **Step 1** into the `Conversation` parameter for the `DialogueInteractable` script: 
![](https://user-images.githubusercontent.com/18709242/73760609-9401a600-473b-11ea-9d1e-8f37927a7d45.png)