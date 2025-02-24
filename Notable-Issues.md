# Notable Issues:

Iffat: When working on the navbar, I had an issue where the cursor would not recognize the <a> tag unless it was certain angle/position. I.E., the cursor would not change to pointer when it would be directly on the <a> tag text. 
* **Why?** This was due to my css properties, specifically the padding and all the margining from buttons, icons, and etc
* **Solution?** I implemented two properties, position and z-index
* **What does position do?** by default elements are of position static, meaning that said elements are not affected or cannot be moved from the properties top, right, bottom, and left. We use the ****relative**** position when we want to move a targeted element without affecting other elements in the document. Additionally, the relative property allows the elements to appear normal flow of the document, which the absolute position cannot. 

**Understand the difference between margin and padding**:
1) Padding: Imagine a css box model. This is the space between the content/elements in the box and the border of the box. To specify, you can use properties such as padding-top, etc
2) Margin: Similar to padding we can also add space. However, it adds space in between the selected element in proximity with surrounding elements. 

**Understand how the form element works and what it houses**
1) The form elements houses all the elements related to document asking about specific user info
2) This ranges from drop down menus, text fields, etc
3) The select element takes an attribute of name. The value for this attribute is used as a reference when attempting to modify the user selection, thus backend. The option element takes the attribute of value. The contents for this attribute allows us to create a value for the actual refernce within the name attribute of the select element. 
