## Event Graphs
### Interaction Event
<img width="1000" height="493" alt="BaseItem_Graph" src="https://github.com/user-attachments/assets/b3d949b9-8bae-4e67-8c41-f2bb7f5a4f4e" />

The interaction event graph constantly checks for interactions initiated by BP_FirstPersonCharacter. This check is done through the Event Tick node. When an interaction is found (the condition nodes are true on the Event Tick) the rest of the nodes will execute. This Event Graph is a template for more complex interactions, so it currently prints a string (Interacted Alert) to notify the player their interaction was a success.