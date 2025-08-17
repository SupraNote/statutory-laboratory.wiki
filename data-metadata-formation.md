

## `data-*` Attributes

### `data-block-scope`
* Expected data type: integer.
* Minimum Acceptable Value: `0`
* Maximum Acceptable Value: infinity.
* Interpretive Value: *See* Scope of the Subparts Canon.
* Additional Required `data-*` Attribute: None.

### `data-content-format`

#### Permissible Values
* `block-list`
* `inline-list`

### `data-content-type`
#### Permissible Values
* `defined-term-set`

#### See also
* `data-content-fragment`

### `data-content-fragment`
Permissible values:
* `term`
* `verb`
* `definition`

##### Optional Additional Attributes for `block-list` and `inline-list`

`data-list-fragment`. Permissible values:
* `chapeau`
* `block-list-item`
* `inline-list-item`

```
Nomenclature:

="[value]" -- permissible attribute value

+  -- an optional or required associated data-* attribute

& data-*="[value]" -- if the upper scope is satisfied and ("&") there is the following associated data-* attribute and specified value, then some additional data-* attributes may be required or permit additional metadata specifications. (See, e.g., & data-content-type="defined-term-set")


data-block-scope
  ="0"
  ="1"
  ="2"
  ="3"
  ="4"
  ="5"
  ="6"
  ="7"

data-content-format
  ="inline-list"
    + data-list-fragment
      ="chapeau"
      ="inline-list-item"
    & data-content-type="defined-term-set"
      + data-content-fragment
        ="term"
        ="verb"
        ="definition"
  ="block-list"
    + data-list-fragment
      ="chapeau"
      ="block-list-item"
    & data-content-type="defined-term-set"
      + data-content-fragment
        ="term"
        ="verb"
        ="definition"
  
```