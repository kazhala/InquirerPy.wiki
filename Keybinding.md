One of the issues `PyInquirer` was facing is the lack of keybinding customization,
especially the highly requested `vim` navigation. `InquirerPy` offers a parameter
`vi_mode` which will automatically apply `vim` keybindings to input buffer as well
as list type prompts navigations.

`InquirerPy` takes the keybindings customization to another level where you can also
customize any supported keybindings with your own keys and filters.

## Default Keybindings

The default keybindings is a classic `emacs` keybindings.

> This is done because on most operating systems, also the Bash shell uses Emacs bindings by default, and that is more intuitive. If however, Vi binding are required, just pass vi_mode=True

### Input Buffer

You can use the regular `emacs` cursor shortcuts to move between words such as `alt-b` and `alt-f` in any input buffer
such as `input`, `secret`, `filepath` and `fuzzy`.

You can reference keybindings through `emacs` [documentation](http://ergoemacs.org/emacs/emacs_keys_basics.html).

### Available actions and keybindings

The following dictionary contains the default keybindings that applies to all list type prompts. Only
`down` and `up` will be active at all time, other actions are only active when the list type prompt is
`multiselect` prompt or `checkbox`.

```python
{
    "down": [
        {"key": "down"},
        {"key": "c-n"},  # ctrl-n
    ],
    "up": [
        {"key": "up"},
        {"key": "c-p"}, # ctrl-p
    ],
    "toggle": [
        {"key": "space"},
    ],
    "toggle-down": [
        {"key": "c-i"}, # tab
    ],
    "toggle-up": [
        {"key": "s-tab"}, # shift + tab
    ],
    "toggle-all": [
        {"key": "alt-r"},
    ],
    "toggle-all-true": [
        {"key": "alt-a"},
    ],
    "toggle-all-false": [],
}
```

## `vi_mode`

All `InquirerPy` prompts accepts a boolean parameter `vi_mode` which will set both the keybinding of input buffer and
list navigation to `vim` keybindings.

```python
from InquirerPy import prompt
from InquirerPy import inquirer

result = prompt(
    questions=[
        {"type": "input", "message": "Name:"},
        {"type": "input", "message": "Address:"},
    ],
    vi_mode=True,
)
result = inquirer.text(message="Name:", vi_mode=True)
```

The input buffer will behave the same as if you enable the `vi` mode in [readline/bash](https://www.gnu.org/software/bash/manual/html_node/Readline-vi-Mode.html). The
navigation `up` and `down` will replace the `emacs` keybindings to `vim`.

```python
{
    "down": [
        {"key": "down"},
        {"key": "j"}, # ctrl-n is removed
    ],
    "up": [
        {"key": "up"},
        {"key": "k"}, # ctrl-p is removed
    ],
    # ....
}
```

## Customizing Keybindings

All the actions/keybinding in the [Available actions and keybindings](#available-actions-and-keybindings) are customizable. Each `InquirerPy` prompt
takes an additional parameter other than `vi_mode` called `keybindings`.

**Checkout a list of available keys and their syntax [here](https://python-prompt-toolkit.readthedocs.io/en/master/pages/advanced_topics/key_bindings.html#list-of-special-keys).**

### keybindings: Dict[str, List[Dict[str, Any]]]

The provided `keybindings` will be merged with the default `keybindings`, the structure of this dictionary is exactly the same as the dictionary
in the [Available actions and keybindings](#available-actions-and-keybindings) section.

The following example enabled `vim` keybindings for input buffer, but still uses `c-n` and `c-p` for list navigations. It also enabled
the shortcut `alt-x` to deselect all choices/checkbox.

```python
from InquirerPy import prompt
from InquirerPy import inquirer

keybindings = {
    "down": [
        {"key": "c-n"},
    ],
    "up": [
        {"key": "c-p"},
    ],
    "toggle-all-false": [{"key": "alt-x"}],
}

result = prompt(
    questions=[
        {
            "type": "list",
            "message": "Select one:",
            "choices": ["Fruit", "Meat", "Drinks", "Vegetable"],
        },
    ],
    vi_mode=True,
    keybindings=keybindings,
)
result = inquirer.select(
    message="Select one:",
    choices=["Fruit", "Meat", "Drinks", "Vegetable"],
    vi_mode=True,
    keybindings=keybindings,
)
```

#### filter: Union[Filter, bool]

Each keybinding also takes another key called `filter` which can be used to determine if certain keys should be enabled/disabled.
The `filter` key can be either a boolean or a `prompt_toolkit` [Conditon](https://python-prompt-toolkit.readthedocs.io/en/master/pages/advanced_topics/filters.html#filters).

##### bool

```python
special_vim = True

keybindings = {
    "down": [
        {"key": "c-j", "filter": special_vim},
    ],
    "up": [
        {"key": "c-k", "filter": special_vim},
    ],
    "toggle-all-false": [{"key": "alt-x"}],
}

# ....
```

##### Filter

```python
from prompt_toolkit.filters.base import Condition

@Condition
def special_vim():
    # logic ...
    return True

keybindings = {
    "down": [
        {"key": "c-j", "filter": special_vim},
    ],
    "up": [
        {"key": "c-k", "filter": special_vim},
    ],
    "toggle-all-false": [{"key": "alt-x"}],
}

# ....
```
