## 37. Visibility 

Definition: Controls whether an element is visible or hidden, but still takes up space. 

Class Pattern: vis_<value> 

Values: visible, hidden, collapse. 

Example: 

html 

`<p class="vis_hidden">Hello</p> `
 

→ Text is hidden but the space remains. 

## 38. Float 

Definition: Moves an element to the left or right, allowing text/content to wrap around it. 

Class Pattern: fl_<value> 

Values: left, right, none. 

Example: 

html 

`<img src="pic.jpg" class="fl_left"> `
 

→ Image floats to the left, text flows around it. 

## 39. Clear 

Definition: Controls how elements behave next to floated elements. 

Class Pattern: cl_<value> 

Values: left, right, both, none. 

Example: 

html 

`<div class="cl_both">Hello</div> `
 

→ Prevents the element from sitting next to floated elements on either side. 

## 40. Z-index 

Definition: Controls the stack order of elements (which one appears on top). 

Class Pattern: z_<number> 

Values: Any integer (0, 10, 100, etc.). Higher values appear above lower ones. 

Example: 

html 

`<div class="z_100">Hello</div>` 
 

→ Element is layered above others with lower z-index. 

## 41. Flex 

Definition: Turns an element into a flex container. 

Class Pattern: flex 

Example: 

html 

`<div class="flex">...</div>` 
 

→ Children are laid out using flexbox. 

## 42. Flex Direction 

Definition: Defines the direction of flex items in the container. 

Class Pattern: flex_dir_<value> 

Values: row, row-reverse, column, column-reverse. 

Example: 

html 

`<div class="flex flex_dir_column">...</div>` 
 

→ Items stacked vertically. 

## 43. Justify Content 

Definition: Aligns items along the main axis. 

Class Pattern: jc_<value> 

Values: flex-start, flex-end, center, space-between, space-around, space-evenly. 

Example: 

html 

`<div class="flex jc_space-between">...</div>` 
 

→ Items spread out with space between. 

## 44. Gap 

Definition: Sets spacing between flex/grid items. 

Class Pattern: gap_<value>_<unit> 

Example: 

html 

`<div class="flex gap_20_px">...</div> `
 

→ 20px gap between items. 

## 45. Align Items 

Definition: Aligns items along the cross axis. 

Class Pattern: ai_<value> 

Values: stretch, flex-start, flex-end, center, baseline. 

Example: 

html 

`<div class="flex ai_center">...</div> `
 

→ Items centered vertically. 

## 46. Align Content 

Definition: Aligns multiple flex lines (when wrapping). 

Class Pattern: ac_<value> 

Values: stretch, flex-start, flex-end, center, space-between, space-around. 

Example: 

html 

`<div class="flex fw_wrap ac_center">...</div>` 
 

→ Lines centered in container. 

## 47. Flex Wrap 

Definition: Controls whether flex items wrap onto multiple lines. 

Class Pattern: fw_<value> 

Values: nowrap, wrap, wrap-reverse. 

Example: 

html 

`<div class="flex fw_wrap">...</div>` 
 

→ Items wrap to new lines if needed. 

## 48. Align Self 

Definition: Overrides align-items for a single flex item. 

Class Pattern: as_<value> 

Values: auto, flex-start, flex-end, center, stretch, baseline. 

Example: 

html 

`<div class="flex"> 
  <div class="as_flex-end">Item</div> 
</div> `
 

→ That item aligns to the bottom. 

 

## 49. Grid Utilities 

`grid → Turns an element into a grid container (display: grid).` 

`g_tc_1fr_2fr_100px → Sets grid-template-columns: 1fr 2fr 100px. `

`g_tr_100px_auto_1fr → Sets grid-template-rows: 100px auto 1fr. `

`g_ar_100px → Sets grid-auto-rows: 100px. `

`g_ac_200px → Sets grid-auto-columns: 200px. `

`g_col_1_3 → Places item from column line 1 to 3 (grid-column: 1 / 3). `

`g_row_2_4 → Places item from row line 2 to 4 (grid-row: 2 / 4). `

`j_items_center → Aligns items horizontally (justify-items: center). `

`p_items_center → Aligns items both horizontally and vertically (place-items: center). `

## 50. Transition Utilities 

`tr_opacity_300ms_ease_0ms → Smoothly changes opacity over 300ms with ease timing. `

Ready transitions (10): 

`tr_fast → 150ms ease `

`tr_medium → 300ms ease `

`tr_slow → 600ms ease `

`tr_bounce → springy bounce effect `

`tr_fade → opacity transition `

`tr_slide → transform slide `

`tr_color → text color transition `

`tr_bg → background-color transition `

`tr_shadow → box-shadow transition `

`tr_scale → scaling transition `

## 51. Animation Utilities 

`anim_td_fade_in_600ms_ease_1 → Fades in over 600ms, ease timing, 1 iteration. `

Ready animations (10): 

`td_fade_in → fade in `

`td_fade_out → fade out` 

`td_slide_up → slide upward `

`td_slide_down → slide downward `

`td_slide_left → slide left` 

`td_slide_right → slide right `

`td_zoom_in → zoom in `

`td_zoom_out → zoom out `

`td_bounce → bounce effect `

`td_spin → full rotation `

## 52. Pseudo-Classes & Pseudo-Elements 

Hover: hov_bg_c_red (red background on hover), hov_opacity_0_6 (opacity 0.6 on hover). 

`Active: act_opacity_0_6 → opacity when clicked. `

`Visited: vis_c_blue → visited link turns blue. `

`Focus: foc_b_2px_solid_blue → blue border on focus. `

`Disabled: dis_opacity_0_5 → faded disabled element. `

`First letter: fl_first-letter → styles the first letter. `

`Before/After: bf_before, af_after → insert content via data-before and data-after. `

## 53. CSS Variables 

`:root { --name: red; --primary: #4f46e5; --radius: 8px; } `

Usage: 

`use_var_bg → background: var(--name) `

`use_var_color → color: var(--primary) `

`use_var_radius → border-radius: var(--radius) `

# 54. Transform Utilities 

`tf_t_x_10px_y_20px → translate by 10px X, 20px Y. `

`tf_r_45deg → rotate 45 degrees. `

`tf_s_1_2 → scale X=1, Y=2. `

`tf_sk_10deg_5deg → skew 10° X, 5° Y. `

`tf_o_center_center → transform origin at center. `

## 55. Filter Utilities 

`flt_blur_4px → blur by 4px. `

`flt_brightness_120% → increase brightness. `

`flt_contrast_110% → increase contrast. `

`flt_grayscale_100% → grayscale effect. `

`flt_hue_90deg → hue rotation. `

`flt_invert_100% → invert colors. `

`flt_opacity_60% → opacity filter. `

`flt_saturate_150% → increase saturation. `

`flt_sepia_80% → sepia tone. `

## 56. Responsive Utilities 

Visibility: 

`sm_hidden → hidden on small screens` 

`md_block → block on medium screens `

`lg_block → block on large screens `

Font sizes: 

`sm_f_s_14 → 14px on small `

`md_f_s_16 → 16px on medium `

`lg_f_s_18 → 18px on large `

## 57. Shapes (10+) 

`shape_circle → circle `

`shape_ellipse → ellipse `

`shape_triangle_up → upward triangle `

`shape_triangle_right → right-pointing triangle `

`shape_square → square `

`shape_rectangle → rectangle `

`shape_pentagon → pentagon `

`shape_hexagon → hexagon `

`shape_star → star `

`shape_cross → cross `

`shape_diamond → diamond`

`shape_parallelogram → parallelogram `