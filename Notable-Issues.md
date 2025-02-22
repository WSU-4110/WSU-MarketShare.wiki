# Notable Issues:

Iffat: When working on the navbar, I had an issue where the cursor would not recognize the <a> tag unless it was certain angle/position. I.E., the cursor would not change to pointer when it would be directly on the <a> tag text. 
* **Why?** This was due to my css properties, specifically the padding and all the margining from buttons, icons, and etc
* **Solution?** I implemented two properties, position and z-index
* **What does position do?** by default elements are of position static, meaning that said elements are not affected or cannot be moved from the properties top, right, bottom, and left. We use the ****relative**** position when we want to move a targeted element without affecting other elements in the document. 