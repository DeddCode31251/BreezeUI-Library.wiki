## 22. Border 

Definition: Border is the line drawn around the padding and content of an element. 

Syntax: 

css 

`border: 2px solid red; `
`border-top: 1px dashed blue; `
 

Example: 

html 

`<div class="b_2px_solid_red">Hello</div> `
 

→ Creates a red border, 2px thick, solid style. 

🟢 Border-Radius 

Definition: Border-radius controls the curvature of the corners of an element. 

Syntax: 

css 

`border-radius: 10px;   /* rounded corners */ `
`border-radius: 50%;    /* perfect circle if width=height */ `
 

Example: 

html 

`<div class="br_10_px">Hello</div> `
 

→ Rounds the corners by 10px. 

## 23. Box-Shadow 

Definition: Box-shadow adds a shadow effect behind an element’s box. 

Syntax: 

css 

`box-shadow: 2px 4px 6px gray;` 
 

2px → horizontal offset 

4px → vertical offset 

6px → blur radius 

gray → shadow color 

Example: 

html 

`<div class="bs_2px_4px_6px_gray">Hello</div> `
 

→ Adds a gray shadow offset by 2px right, 4px down, blurred 6px. 

## 24. Box-Sizing 

Definition: Box-sizing defines how the browser calculates the element’s total width and height. 

Values: 

content-box → default; width/height apply only to content, padding and border are added outside. 

border-box → width/height include content, padding, and border. 

Syntax: 

css 

`box-sizing: border-box; `
 

Example: 

html 

`<div class="bx_sz_border-box">Hello</div> `
 

→ Ensures padding and border are included in the element’s total size. 

 
