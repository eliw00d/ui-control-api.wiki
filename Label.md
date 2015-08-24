## Constructor Summary
**Label()**  
**Label(_String_ text)**  

## Method Summary
_Number_ **getHorizontalAlignment()**
> Gets the horizontal alignment for the label. Default is LAH_Justify.

_void_ **setHorizontalAlignment(_Number_ horizontalAlignment)**
> Sets the horizontal alignment for the label. Options are: LAH_Justify, LAH_Left, LAH_Center, and LAH_Right.

_Number_ **getVerticalAlignment()**
> Gets the vertical alignment for the label. Default is LAV_None.

_void_ **setVerticalAlignment(_Number_ verticalAlignment)**
> Sets the vertical alignment for the label. Options are: LAV_None, LAV_Top, LAV_Center, and LAV_Bottom.

_Boolean_ **isBolded()**
> Gets whether the label is bolded. Default is false.

_void_ **setBolded(_Boolean_ isBolded)**
> Sets whether the label is bolded.

_Boolean_ **isItalicized()**
> Gets whether the label is italicized. Default is false.

_void_ **setItalicized(_Boolean_ isItalicized)**
> Sets whether the label is italicized. 

_Number_ **getFontSize()**
> Gets the font size of the label. Default is 12.

_void_ **setFontSize(_Number_ fontSize)**
> Sets the font size of the label.

_String_ **getText()**
> Gets the text of the label. Default is "".

_void_ **setText(_String_ text)**
> Sets the text of the label. Options are: "$\<ModID>:\<LocStringID>", and "$\<LocStringID>".

_void_ **onAdd(_String_ path)**
> Adds the label to the given path. Do not call this method, it is called automatically by the adding Control.

## Inherited Method Summary
See [Control](https://github.com/eliw00d/UIControlAPI/wiki/Control)