This page documents the guide to customize the color and UI of the prompt.

## Color

### Components

![style1](https://kazhala-public-shit.s3-ap-southeast-2.amazonaws.com/inquirerpy-style1.png)
![style2](https://kazhala-public-shit.s3-ap-southeast-2.amazonaws.com/inquirerpy-style2.png)
![style3](https://kazhala-public-shit.s3-ap-southeast-2.amazonaws.com/inquirerpy-style3.png)

### Default Style

The default style is based on onedark color scheme ([reference](https://github.com/joshdick/onedark.vim/blob/master/colors/onedark.vim)).

```python
{
    "questionmark": "#e5c07b",
    "answer": "#61afef",
    "input": "#98c379",
    "question": "",
    "instruction": "",
    "pointer": "#61afef",
    "checkbox": "#98c379",
    "separator": "",
    "skipped": "#5c6370",
    "validator": "",
    "marker": "#e5c07b",
    "fuzzy_prompt": "#c678dd",
    "fuzzy_info": "#98c379",
    "fuzzy_border": "#4b5263",
    "fuzzy_match": "#c678dd",
}
```

### Syntax

Applying basic style.

```python
{
    "questionmark": "blue"
}
```

Coloring both foreground and background.

```python
{
    "questionmark": "fg:#e5c07b bg:#ffffff"
}
```

Adding additional styles to text.

```python
{
    "questionmark": "fg:#e5c07b bg:#ffffff underline bold"
}
```

### Available options

#### Colors

- ANSI color palette: `ansired`
- Named color: `red`
- Hexadecimal notation: `#ffffff`

#### Text

- `underline`
- `italic`
- `bold`
- `reverse`
- `hidden`
- `blink`

##### Negative variants

- `noblink`
- `nobold`
- `nounderline`
- `noreverse`
- `nohidden`
- `noitalic`

### Support

The styling functionality leverages `prompt_toolkit`. For more reference of the styling options, visit `prompt_toolkit` [documentation](https://python-prompt-toolkit.readthedocs.io/en/master/pages/advanced_topics/styling.html).

The colors and styling support will be limited by the terminal and font and experince may vary. Avoid
adding styles such as `italic` since lots of font or terminal doesn't support it.
