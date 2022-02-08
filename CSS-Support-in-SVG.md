ThorVG supports CSS scripts in SVG since v0.8. There are three general ways to use CSS styling in an SVG file:

- inline styling - supported in TVG at [v0.8]
- internal CSS style sheets - currently under development at [v0.8]
- external CSS style sheets - not supported yet at [v0.8]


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
We are currently gradually introducing this method into TVG.

In the table below you can find the supported features, the ones that we plan to support and some that we can consider, especially on demand.

Within the internal CSS styling different selectors have different precedence - the more specific the selector is, the higher its precedence. For the selectors currently introduced into the TVG, starting with the one with the highest precedence:
- type and class selector 
- class selector
- type selector

## Example:
In the svg file below you can see the example usage of each of mentioned selectors:

```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 150 100">
 <defs>
  <style>
    rect.mineStyle1 {
        fill: blue; stroke: #3399ff;
    }
    .mineStyle2 {
        fill: red; stroke: pink;
    }
    rect {
        fill: #00cc00; stroke: #99ff33; stroke-width: 5;
    }
  </style>
 </defs>
 
 <!-- type selector: a green rect -->
 <rect x="5"  y="5"  width="50" height="50" />
 
 <!-- type and class selector: a blue rect -->
 <rect x="45" y="25" width="50" height="50" class="mineStyle1" />
 
 <!-- class selector: a red shape -->
 <rect x="85" y="45" width="50" height="50" class="mineStyle2" />
 <circle cx="110" cy="70" r="15" class="mineStyle2" stroke-width="5"/>
 
 <!-- selector with the highest precedence overwrites the other ones: a blue rect -->
 <rect x="5" y="75" width="20" height="20" class="mineStyle1" class="mineStyle2" />
</svg>
``` 

The result should look as follows:

![internal_style_prec](https://user-images.githubusercontent.com/67589014/151678659-8548eb57-54b5-466b-9b11-05839c8430a1.png)

## The current status of development:

Feature | Status
------- | ------
type selector `tag`                 | done
class selector `.name`              | done
type+class selector `tag.name`      | done
id selector `#id`                   | tbd 
combined selectors `tag1 > tag2`    | to consider
gradients/stops styling support     | tbd
styling inside CDATA block          | done
proper precedence                   | done
define style after it is used       | done
style attributes (type, media, id)  | to consider
geometry attributes (SVG2 only)     | to consider
`!important` property               | to consider  
apply style to defs children nodes? | to check



# External CSS style sheets
Not supported in TVG (let us know in case you need it).
