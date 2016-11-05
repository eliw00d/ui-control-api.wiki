## Method Summary
_String_ **getPath()**
> Gets the path of the control. Default is "". 

_void_ **setPath(_String_ path)**
> Sets the path of the control. 

_String_ **getName()**
> Gets the name of the control. Default is "".

_void_ **setName(_String_ name)**
> Sets the name of the control. 

_Number_ **getX()**
> Gets the x-coordinate of the control. Default is 0.

_Number_ **getY()**
> Gets the y-coordinate of the control. Default is 0.

_void_ **setLocation(_Number_ x, _Number_ y)**
> Sets the location of the control. 

_Number_ **getWidth()**
> Gets the width of the control. Default is 0.

_Number_ **getHeight()**
> Gets the height of the control. Default is 0.

_void_ **setSize(_Number_ width, _Number_ height)**
> Sets the size of the control.

_void_ **setBounds(_Number_ x, _Number_ y, _Number_ width, _Number_ height)**
> Sets the bounds of the control. 

_Color_ **getColor()**
> Gets the color of the control. Default is nil.

_void_ **setColor(_Color_ color)**
> Sets the color of the control.

_Table_ **getChildren()**
> Gets the children of the control. Default is {}.

_Table_ **has(_Control_ child)**
> Checks to see if this Control has a given Child. Default is false.

_void_ **add(_Control_ child)**
> Adds a child to the control. 

_void_ **_onAdd(_String_ path)**
> Adds the control to the given path. Do not call this method, it is called automatically by the adding control.

_void_ **clear()**  
> Clears the children of the control. 

_void_ **remove(_Control_ childToRemove)**
> Removes a child from the control.

_Control_ **getParent()**
> Gets the parent of the control. Default is nil.

_void_ **setParent(_Control_ parent)**
> Sets the parent of the control. 