# Table of Contents

* [CSS](#css)
    * [CSS Measurement Units](#css-measurement-units)
* [React](#react)
    * [Import Statement](#import-statement)
        * [Import Grouping](#import-grouping)
        * [Import PropTypes](#import-proptypes)

# CSS

## CSS Measurement Units
We are using different CSS units for different purposes.

|Purpose|Unit|
|-----|:---:|
|Media Query|**em**|
|Font Sizing|**rem**|
|Box Sizing (Margin, Border, Padding, Content)|**rem**|
|Box Sizing exceptions (e.g. Very thin border which doesn't need to adapt to font-size)|**px**|

# React

## Import Statement

### Import Grouping
Import statements are divided into 2 sections:
1. **Node Modules**: Imported modules from npm
2. **Application Modules**: Developed modules in the application, including `js`, `css`, `images`, etc.

Both sections has to be separated with *a single linebreak*, such as this example:

```js
import React from 'react';

import Module from './Module';
import style from './Module.css';
```

### Import PropTypes

**Always** use `T` identifier as an alias for `PropTypes` for the sake of a concise `propTypes` definition.

```js
import { PropTypes as T } from 'react';
⋮
ComponentName.propTypes = {
  text: T.string.isRequired,
  number: T.number,
  item: T.shape({
    id: T.string.isRequired,
    name: T.string.isRequired,
    ⋮
  })
  ⋮
}
```
