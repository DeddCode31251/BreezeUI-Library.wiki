## 25. Background Image 

Definition: Sets an image as the background of an element. 

Class Pattern: bg_img_<url> 

Example: 

html 

`<div class="bg_img_https://example.com/bg.png">Hello</div> `
 

→ Applies the image as background. 

## 26. Background Repeat 

Definition: Controls if/how the background image repeats. 

Class Pattern: bg_rep_<value> 

Values: repeat, no-repeat, repeat-x, repeat-y. 

Example: 

html 

`<div class="bg_rep_no-repeat">Hello</div> `
 

→ Background image shown once, no repetition. 

## 27. Background Size 

Definition: Defines how the background image is scaled. 

Class Pattern: bg_sz_<value> 

Values: cover, contain, auto, or custom sizes (100% auto). 

Example: 

html 

`<div class="bg_sz_cover">Hello</div>` 
 

→ Image covers the entire element. 

## 28. Background Position 

Definition: Sets the starting position of the background image. 

Class Pattern: bg_pos_<value> 

Values: center, top left, bottom right, etc. 

Example: 

html 

`<div class="bg_pos_top_left">Hello</div>` 
 

→ Image positioned at the top-left corner. 

## 29. Background Attachment 

Definition: Determines if the background scrolls with the page or stays fixed. 

Class Pattern: bg_att_<value> 

Values: scroll, fixed, local. 

Example: 

html 

`<div class="bg_att_fixed">Hello</div>` 
 

→ Background stays fixed when scrolling. 

## 30. Background Clip 

Definition: Defines how far the background extends (border, padding, or content box). 

`Class Pattern: bg_clip_<value>` 

Values: border-box, padding-box, content-box, text. 

Example: 

html 

`<div class="bg_clip_content-box">Hello</div>` 
 

→ Background only inside the content box. 

## 31. Background Origin 

Definition: Sets the origin area for background positioning. 

Class Pattern: bg_org_<value> 

Values: border-box, padding-box, content-box. 

Example: 

html 

`<div class="bg_org_padding-box">Hello</div>` 
 

→ Background positioned relative to padding box. 

## 32. Background Linear Gradient 

Definition: Creates a smooth transition between colors in a straight line. 

Class Pattern: bg_lin_grad_<direction>_<color1>_<color2> 

Example: 

html 

`<div class="bg_lin_grad_to_right_red_blue">Hello</div>` 
 

→ Gradient from red to blue, left → right. 

## 33. Background Radial Gradient 

Definition: Colors radiate outward from a center point. 

Class Pattern: bg_rad_grad_<shape>_<color1>_<color2> 

Example: 

html 

`<div class="bg_rad_grad_circle_red_blue">Hello</div>` 
 

→ Circular gradient from red at center to blue at edges. 

## 34. Background Conic Gradient 

Definition: Colors rotate around a center point like a pie chart. 

Class Pattern: bg_con_grad_<position>_<color1>_<color2> 

Example: 

html 

`<div class="bg_con_grad_at_center_red_blue">Hello</div>` 
 

→ Conic gradient centered, red to blue rotation. 

 

 

## 35. Display 

Definition: Controls how an element is displayed in the layout. 

Class Pattern: d_<value> 

Values: block, inline, inline-block, flex, grid, none. 

Example: 

html 

`<div class="d_flex">Hello</div>` 
 

→ Displays the element as a flex container. 

## 36. Position 

Definition: Specifies how an element is positioned in the document. 

Class Pattern: pos_<value> 

Values: static (default), relative, absolute, fixed, sticky. 

Example: 

html 

`<div class="pos_absolute">Hello</div> `
 

→ Positions the element absolutely relative to its nearest positioned ancestor. 
