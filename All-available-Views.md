# <a name="Views" />Views

## Base Components
1. [View](#View)
1. [ViewGroup](#ViewGroup)
1. [Button](#Button)
1. [Fields](#BaseField)
  - [TextField](#TextField)
  - [NumberField](#NumberField)
  - [ColorField](#ColorField)
  - [BoundsField](#BoundsField)
  - [CurveField](#CurveField)
  - [RectField](#RectField)
  - VectorField
1. Checkbox
1. Dropdown
1. Divider
1. Flex
1. HelpBox
1. Label
1. Slider

## Extended Components
1. ChooseDirectory
1. Pager
1. empty

<br/><br/>
## <a name="View" />View
### Constants
Name | Type | Value | Description
---- | ---- | ------- | -----------
`MATCH_PARENT` | float | -1f | Used for _Width/Height_. The View tries to expand to the full size of its parent for the dimension this value is set on.
WRAP_CONTENT | float | -2f | The View will be as big as its content for the dimension this value is set on.
UNSET | int | -3 | Used for _Min/Max Width/Height_.
VISIBLE | int | 1 | Used for _Visible_. A view set to this value is always visible.
INVISIBLE | int | 2 | Used for _Visible_. A view set to this value is not visible but takes the space it would take if it was visible. *Note: INVISIBLE is currently in BETA.*
GONE | int | 3 | Used for _Visible_. A view set to this value is never visible and doesn't take any space.

<br/>
### Attributes
Name | Type | Default | Description
---- | ---- | ------- | -----------
Id | string | null | The View's Id. A [ViewGroup](#ViewGroup) allows to find its children by Id to easily access and reference them.
Tag | object | null | Can be used to store any sort of value you want to associate with the _View_. Useful for click listeners etc.
Parent | ViewGroup | null | The parent this View is layouted in. Can be _null_ if the _View_ itself is root element of a layout.
Width | float | MATCH_PARENT | The View's width. If a _0f < value < 1f_ the View's width will be the given percentage of its _Parent_ width. E.g., _0.8f = 80%_ width of its _Parent_. *Note: Percentage sizing is currently BETA.*
Height | float | WRAP_CONTENT | The View's height. Height does not percentage sizing just now.
MinWidth | int | UNSET | The View's minimum width.
MinHeight | int | UNSET | The View's minimum height.
MaxWidth | int | UNSET | The View's maximum width.
MaxHeight | int | UNSET | The View's maximum height.
Icon | Texture | null | Icon used for GUIContent.
Tooltip | Texture | null | Tooltip used for GUIContent.
Enabled | bool | true | If _false_, the _View_ is not clickable and gets rendered with a slightly different style which indicates it's disabled. 
Visible | int | VISIBLE | Possible values: _VISIBLE_, _INVISIBLE_, _GONE_. Allows you to control whether the _View_ is visible or not. 
Style | GUIStyle | base style | Returns the _View's_ GUIStyle used for rendering. See #getBaseStyle().

<br/>
### Methods
Name | Description
---- | -----------
static void Render(IKairosEditorWindow, View) | Renders a _View_ with a given window as its context. You only need this method if you want to create very custom Unity behavior and know what you are doing.
abstract void Create() | This method is used to execute Unity related GUI code to render the View. E.g., a [Button](#Button) would invoke _GUILayout.Button(...)_ in there.
abstract GUIStyle GetBaseStyle() | Returns the base style this View should extend.
GUILayoutOption[] GetLayoutOptions() | Returns layout options based on the _Width/Height_ etc. for this _View_. The returned value is intended to be used in combination with using Unity related GUI code in the _View's_ _Create()_ method. 
void CloneInto(View) | Clones the current _View_ into the given one. Override for custom Views. Make sure to call base implementation.
GUIStyle GetRenderStyle() | Returns the style used for rendering. This will usually return the same value as _Style_ and only differ, if the _View_ or its _Parent_ is not VISIBLE. In this case a custom Style is returned which does not contain any textures.
bool IsParentInvisible() | Returns _true_ if the _Parent_ or any of its parents further up the tree are _INVISIBLE_.
bool IsParentEnabled() | Returns _true_ if the _Parent_ and all its parents further up the tree are enabled.
void RemoveFromParent() | Removes this View from its _Parent_ if it's attached to one.
void SetTextAlignment(TextAnchor) | Allows you to control the text alignment e.g., for [Buttons](#Button).
void SetTextSize(int) | Sets the text's size for this View.
void SetTextColor(Color) | Sets the text's color for this View.
void SetTextColorPressed(Color) | Sets the text's color when the View is pressed down.
void SetBackgroundColor(Color) | Sets the View's background color.
Color GetBackgroundColor() | Returns the View's background color.
void SetPadding(int,int,int,int) | Set the View's padding (top, right, bottom, left).
void SetPadding(int,int) | Set the View's padding (horizontal, vertical).
void SetMargin(int,int,int,int) | Set the View's margin (top, right, bottom, left).
void SetMargin(int,int) | Set the View's margin (horizontal, vertical).
void OnProcessAttribute(string, string, ViewAttributes) | Invoked to handle unhandled custom XML attributes when the View is inflated. This is used to support custom XML attributes for custom Views. Override and call base implementation to handle attributes yourself.

<br/>
### Handler
Name | Type | Default | Description
---- | ---- | ------- | -----------
OnClickListener | void OnClick (View view) | null | Invoked if the user clicks onto this _View_.




<br/><br/><br/>
## <a name="ViewGroup" />ViewGroup > [View](#View)
### Usage example

<br/>
### Attributes
Name | Type | Default | Description
---- | ---- | ------- | -----------
Label | string | "Group Label" | If the ViewGroup is _Toggable_ or _Foldable_ a label allows you to give the group a name.
LabelIcon | Texture | null | Allows you to display an icon in combination with a _Label_.
LabelTooltip | string | null | Allows you to display a tooltip in combination with a _Label_.
Children | List<View> | {} | Returns all children added to this ViewGroup. 
Scrollable | bool | false | If _true_, the ViewGroup will add scrollbars if its content grows too big instead of clipping it.
Toggable | bool | false | If _true_, the ViewGroup will show a toggle to enabled and disable the ViewGroup and its children.
Toggled | bool | true | Returns _true_ if the ViewGroup is currently toggled. See _Toggable_.
Foldable | bool | false | If _true_, the ViewGroup can be collapsed/expanded to show/hide its content.
Expanded | bool | true | Returns _true_ if the ViewGroup is currently expanded. See _Foldable_.
ShowVerticalScrollbarAlways | bool | false | If _true_ a vertical scrollbar will be visible even if the ViewGroup's content is not overflowing the ViewGroup's height.
ShowHorizontalScrollbarAlways | bool | false | If _true_ a horizontal scrollbar will be visible even if the ViewGroup's content is not overflowing the ViewGroup's width.

<br/>
### Methods
Name | Description
---- | -----------

<br/>
### Handler
Name | Type | Default | Description
---- | ---- | ------- | -----------
OnFoldingChangedListener | void OnFoldingChanged (ViewGroup,bool) | null | Notified whenever the View is expanded or collapsed.




<br/><br/><br/>
## <a name="Button" />Button > [View](#View)
### Usage example

<br/>
### Attributes
Name | Type | Default | Description
---- | ---- | ------- | -----------
Text _(bindable)_ | string | "Button" | Text of the Button

<br/>
### Handler
Name | Type | Default | Description
---- | ---- | ------- | -----------
OnClickListener | void OnClick (View view) | null | Inherited from [View#OnClickListener](#View-OnClickListener) but due to its so prominent use-case in a Button it's explicitly listed here.




<br/><br/><br/>
## <a name="BaseField" />BaseField > [View](#View)
### Usage example

<br/>
### Attributes
Name | Type | Default | Description
---- | ---- | ------- | -----------
Label _(bindable)_ | string | null | A label displayed in front of the field. 
Readonly _(bindable)_ | bool | false | If _true_ the user can not change the field's value.

<br/>
## <a name="TextField" />TextField > [BaseField](#BaseField)
### Usage example

<br/>
### Attributes
Name | Type | Default | Description
---- | ---- | ------- | -----------
Text _(bindable)_ | string | "Button" | Text of the Button
SingleLine | bool | false | If _true_, all the TextField's Text is displayed in one line.
Password _(bindable)_ | bool | false | If _true_, the Text's characters are replaced with '*'.
Delayed | bool | false | If _true_, the change listener will be notified only if the View loses focus.
Pattern | string | null | A regular expression which should be used to validate the entered Text. Use this in combination with Invalid. If _null_ Pattern is not used.
Invalid | string | null | A View's Id. The [View](#View) with the given Id will be made visible when the entered Text doesn't match the given _Pattern_. If the Text matches the _Pattern_, the View will be hidden.
Chars | string | null | A regular expression which is used to validate a newly entered character. If the character does not match the pattern it will be ignored. If _null_ no character validation.

<br/>
### Methods
Name | Description
---- | -----------
bool Valid() | Returns _true_ if _Text_ matches _Pattern_. 

<br/>
### Handler
Name | Type | Default | Description
---- | ---- | ------- | -----------
OnChangeListener | void OnChange (View view) | null | Invoked whenever the user changes the field's Text.


<br/><br/><br/>
## <a name="NumberField" />NumberField > [BaseField](#BaseField)
### Usage example

<br/>
### Constants
Name | Type | Value | Description
---- | ---- | ------- | -----------
INT | int | 1 | _Type_ for the field to allow input of integers.
FLOAT | int | 2 | _Type_ for the field to allow input of floats.
DOUBLE | int | 3 | _Type_ for the field to allow input of doubles.
LONG | int | 4 | _Type_ for the field to allow input of longs.

<br/>
### Attributes
Name | Type | Default | Description
---- | ---- | ------- | -----------
Type | int | INT | Valid values: _INT_, _LONG_, _FLOAT_, _DOUBLE_. 
Delayed | bool | false | If _true_, the change listener will be notified only if the View loses focus.

<br/>
### Methods
Name | Description
---- | -----------
void SetValue(Bindable<int>) | Sets the field's value to the given _int_. No-op if _Type_ is not _INT_.
void SetValue(Bindable<long>) | Sets the field's value to the given _long_. No-op if _Type_ is not _LONG_.
void SetValue(Bindable<float>) | Sets the field's value to the given _float_. No-op if _Type_ is not _FLOAT_.
void SetValue(Bindable<double>) | Sets the field's value to the given _double_. No-op if _Type_ is not _DOUBLE_.
int IntValue() | Returns the field's current value. Returns _0_ if _Type_ is not _INT_.
long LongValue() | Returns the field's current value. Returns _0_ if _Type_ is not _LONG_.
float FloatValue() | Returns the field's current value. Returns _0.0f_ if _Type_ is not _FLOAT_.
double DoubleValue() | Returns the field's current value. Returns _0.0d_ if _Type_ is not _DOUBLE_.

<br/>
### Handler
Name | Type | Default | Description
---- | ---- | ------- | -----------
OnChangeListener | void OnChange (View view) | null | Invoked whenever the user changes the field's value.


<br/><br/><br/>
## <a name="ColorField" />ColorField > [BaseField](#BaseField)
### Usage example

<br/>
### Attributes
Name | Type | Default | Description
---- | ---- | ------- | -----------
Color _bindable_ | Color | black | The color selected by the user.

<br/>
### Handler
Name | Type | Default | Description
---- | ---- | ------- | -----------
OnChangeListener | void OnChange (View view) | null | Invoked whenever the user changes the field's value.


<br/><br/><br/>
## <a name="BoundsField" />BoundsField > [BaseField](#BaseField)
### Usage example

<br/>
### Attributes
Name | Type | Default | Description
---- | ---- | ------- | -----------
Bounds _bindable_ | UnityEngine.Bounds | null | The bounds selected by the user.

<br/>
### Handler
Name | Type | Default | Description
---- | ---- | ------- | -----------
OnChangeListener | void OnChange (View view) | null | Invoked whenever the user changes the field's value.


<br/><br/><br/>
## <a name="CurveField" />CurveField > [BaseField](#BaseField)
### Usage example

<br/>
### Attributes
Name | Type | Default | Description
---- | ---- | ------- | -----------
Curve _bindable_ | AnimationCurve | Linear(0,0,10,10) | The curve selected by the user.

<br/>
### Handler
Name | Type | Default | Description
---- | ---- | ------- | -----------
OnChangeListener | void OnChange (View view) | null | Invoked whenever the user changes the field's value.


<br/><br/><br/>
## <a name="RectField" />RectField > [BaseField](#BaseField)
### Usage example

<br/>
### Attributes
Name | Type | Default | Description
---- | ---- | ------- | -----------
Rect _bindable_ | Rect | null | The rect selected by the user.

<br/>
### Handler
Name | Type | Default | Description
---- | ---- | ------- | -----------
OnChangeListener | void OnChange (View view) | null | Invoked whenever the user changes the field's value.





