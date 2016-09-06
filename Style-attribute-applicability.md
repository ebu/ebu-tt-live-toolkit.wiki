This page reformats the relevant data in the TTML1 spec relating to style attributes' inheritance, relationship to parents, and applicability.

Namespaces are omitted for simplicity - most are in `tts`; `multiRowAlign` and `linePadding` are in `ebutts`.

Note that `padding` is defined by Tech3350 to apply to `p` in addition to `region`, but is only defined by TTML to apply to `region`.

The following "Relationship to parent" values are used to describe the interpretation of the attribute in relationship to the style defined on the parent element:
* none - a non-inherited attribute has no relationship to its parent element
* overwrites - an attribute overwrites the value of the style inherited from the parent element
* multiplies - an attribute modifies (by multiplication) the value of the style inherited from the parent element; this only applies to percentage values of the `fontSize` attribute

|Attribute|Initial|Inherited|Relationship to parent|Applicable to|
|---------|-------|---------|----------------------|-------------|
|`backgroundColor`|`transparent`|no|none|`body div p region span`|
|`color`|n/a|yes|overwrites|`span`|
|`direction`|`ltr`|yes|overwrites|`p span`|
|`displayAlign`|`before`|no|none|`region`|
|`extent`|`auto`|no|none|`tt region`|
|`fontFamily`|`default`|yes|overwrites|`span`|
|`fontSize`|`1c`|yes|overwrites unless %; if % then multiplies parent|`span`|
|`fontStyle`|`normal`|yes|overwrites|`span`|
|`fontWeight`|`normal`|yes|overwrites|`span`|
|`lineHeight`|`normal`|yes|overwrites|`p`|
|`linePadding`|`0c`|yes|overwrites|`body div p`|
|`multiRowAlign`|`auto`|yes|overwrites|`p`|
|`origin`|`auto`|no|none|`region`|
|`overflow`|`hidden`|no|none|`region`|
|`padding`|`0px`|no|none|`region p`|
|`showBackground`|`always`|no|none|`region`|
|`textAlign`|`start`|yes|overwrites|`p`|
|`textDecoration`|`none`|yes|overwrites|`span`|
|`unicodeBidi`|`normal`|no|none|`p span`|
|`wrapOption`|`wrap`|yes|overwrites|`span`|
|`writingMode`|`lrtb`|no|none|`region`|

