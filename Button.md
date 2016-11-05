## Constructor Summary
**Button:new()**    
**Button:new(_String_ text, _String_ icon)**  

## Method Summary
_Boolean_ **isEnabled()**
> Gets whether the button is enabled. Default is true.

_void_ **setEnabled(_Boolean_ isEnabled)**
> Sets whether the button is enabled. 

_String_ **getIcon()**
> Gets the icon for the button. Default is "".

_void_ **setIcon(_String_ icon)**
> Sets the icon for the button. Options are: "ModIcons_\<ModID>_\<Filename>", where Filename can include subfolders.

_Number_ **getIconStyle()**
> Gets the icon style for the button. Default is [BIS_Icon](https://github.com/eliw00d/UIControlAPI/wiki/BIS_Icon).

_void_ **setIconStyle(_Number_ iconStyle)**
> Sets the icon style for the button. Options are: [BIS_Icon](https://github.com/eliw00d/UIControlAPI/wiki/BIS_Icon), and [BIS_IconState](https://github.com/eliw00d/UIControlAPI/wiki/BIS_IconState). 

_String_ **getTag()**
> Gets the tag for the button. Default is "".

_void_ **setTag(_String_ tag)**
> Sets the tag for the button.

_String_ **getText()**
> Gets the text for the button. Default is Loc_Empty().

_void_ **setText(_String_ text)**
> Sets the text for the button. 

_String_ **getCallback()**
> Gets the callback for the button. Default is "".

_void_ **setCallback(_Function_ func)**
> Sets the callback for the button. 

_void_ **_onAdd(_String_ path)**
> Adds the button to the given path. Do not call this method, it is called automatically by the adding control.

## Inherited Method Summary
See [Control](https://github.com/eliw00d/UIControlAPI/wiki/Control)