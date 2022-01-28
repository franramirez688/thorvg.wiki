There are three general ways to use CSS styling in an SVG file:
- inline styling - supported in TVG
- internal CSS style sheets - currently under development
- external CSS style sheets - not supported yet


# Inline styling
Supported in TVG.

It's a method with the highest precedence - it overwrites the values set using the attributes and all other methods of CSS styling.

## Example:
```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="-2 -2 20 20">
    <rect width="10" height="10" style="fill:blue; stroke: #3399ff" fill="red" stroke-width="3"/>
</svg>
``` 

The result should look as follows:

![inline_style](https://user-images.githubusercontent.com/67589014/151456290-a96c32be-fe2e-455d-b48a-1a264a8f9f7f.png)

It's worth to notice, that the `fill="red"` attribute, as it has the lowest precedence, does not overwrite the one set in the style attribute.


# Internal CSS style sheets 
We are currently introducing this method in TVG.

## Example:
```
<svg viewBox="-2 -2 20 20">
  <style>
    rect {fill: #00cc00; stroke: red; stroke-width: 3}
  </style>
 <rect x="0" y="0" width="10" height="10" fill="red" style="stroke: #99ff33"/>
</svg>
``` 

The result should look as follows:

![internal_style](https://user-images.githubusercontent.com/67589014/151463599-976db1b8-72d2-4b9b-908e-fe6644178c22.png)

## The current status of development:

Feature | Status
------- | ------
type selector `tag`                 | done (for graphic tags)
class selector `.name`              | done (for graphic tags)
type+class selector `tag.name`      | done (for graphic tags)
the above selectors for group tags  | tbd
clipath and masks support           | tbd
id selector `#id`                   | tbd 
combined selectors `tag1 > tag2`    | to consider
gradients, stops                    | tbd
styling inside CDATA block          | done
proper precedence                   | done
define style after it is used       | done
style attributes (type, media, id)  | to consider
geometry attributes (SVG2 only)     | to consider
`!important` property               | to consider  
apply style to defs children nodes? | to check



# External CSS style sheets
Not supported in TVG (let us know in case you need it).
