### Scripts
   - TextSizer: for making sure the dialogue bubble is dynamic
   - Conversation: scriptable object that holds conversation scripts
   - SpeakerUI: script connected to player/NPC, so that positioning of the textbox is correct 
   - DialogueInteractable: script connected to NPC/interactable to trigger conversation 

### Prefabs
* SpeechBubble: holds the text, SpeakerUI and TextSizer scripts that allows the bubble to be dynamic and follow the player

### How to create a dialogue
1. Under `Assets/Dialogue/Conversation` right-click and Create > Conversation: 

2. Enter the number of lines that the script will have:

3. For each line, enter the text and whether or not the character speaking is Birdie:

4. 