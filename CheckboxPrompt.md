A list prompt with checkbox display.

How does it different from other list prompts with `multiselect`? With
other list prompts that enables `multiselect`, the minimum choice selection
will always be 1 (when user doesn't select anything, the current highlighted choice will be selected).
With `checkbox` prompt, the current highlighted choice will not be automatically selected.

```python
class CheckboxPrompt(BaseListPrompt):
    def __init__(
        self,
        message: Union[str, Callable[[SessionResult], str]],
        choices: Union[Callable[[SessionResult], List[Any]], List[Any]],
        default: Any = None,
        style: InquirerPyStyle = None,
        vi_mode: bool = False,
        qmark: str = "?",
        pointer: str = INQUIRERPY_POINTER_SEQUENCE,
        enabled_symbol: str = INQUIRERPY_FILL_HEX_SEQUENCE,
        disabled_symbol: str = INQUIRERPY_EMPTY_HEX_SEQUENCE,
        instruction: str = "",
        transformer: Callable[[Any], Any] = None,
        filter: Callable[[Any], Any] = None,
        height: Union[int, str] = None,
        max_height: Union[int, str] = None,
        validate: Union[Callable[[Any], bool], Validator] = None,
        invalid_message: str = "Invalid input",
        keybindings: Dict[str, List[Dict[str, Any]]] = None,
        show_cursor: bool = True,
    ) -> None:
```

## Example

![demo](https://assets.kazhala.me/InquirerPy/checkbox.gif)

<details open>
  <summary>Classic Syntax (PyInquirer)</summary>

```python
from InquirerPy import prompt
from InquirerPy.separator import Separator

def question1_choice(_):
    return [
        {"name": "Sydney", "value": "ap-southeast-2", "enabled": True},
        {"name": "Singapore", "value": "ap-southeast-1", "enabled": False},
        Separator(),
        "us-east-1",
        "us-west-1",
    ]

def question2_choice(_):
    return [
        {"enabled": False, "name": "Apple", "value": "Apple"},
        {"enabled": False, "name": "Cherry", "value": "Cherry"},
        {"enabled": False, "name": "Orange", "value": "Orange"},
        {"enabled": False, "name": "Peach", "value": "Peach"},
        {"enabled": False, "name": "Melon", "value": "Melon"},
        {"enabled": False, "name": "Strawberry", "value": "Strawberry"},
        {"enabled": False, "name": "Grapes", "value": "Grapes"},
    ]

questions = [
    {
        "type": "checkbox",
        "message": "Select regions:",
        "choices": question1_choice,
        "transformer": lambda result: "%s region%s selected"
        % (len(result), "s" if len(result) > 1 else ""),
    },
    {
        "type": "checkbox",
        "message": "Pick your favourites:",
        "choices": question2_choice,
        "validate": lambda result: len(result) >= 1,
        "invalid_message": "should be at least 1 selection",
        "instruction": "(select at least 1)",
    },
]

result = prompt(questions, vi_mode=True)
```

</details>

<details open>
  <summary>Alternate Syntax</summary>

```python
from InquirerPy import inquirer
from InquirerPy.separator import Separator

def question1_choice(_):
    return [
        {"name": "Sydney", "value": "ap-southeast-2", "enabled": True},
        {"name": "Singapore", "value": "ap-southeast-1", "enabled": False},
        Separator(),
        "us-east-1",
        "us-west-1",
    ]

def question2_choice(_):
    return [
        {"enabled": False, "name": "Apple", "value": "Apple"},
        {"enabled": False, "name": "Cherry", "value": "Cherry"},
        {"enabled": False, "name": "Orange", "value": "Orange"},
        {"enabled": False, "name": "Peach", "value": "Peach"},
        {"enabled": False, "name": "Melon", "value": "Melon"},
        {"enabled": False, "name": "Strawberry", "value": "Strawberry"},
        {"enabled": False, "name": "Grapes", "value": "Grapes"},
    ]

regions = inquirer.checkbox(
    message="Select regions:",
    choices=question1_choice,
    transformer=lambda result: "%s region%s selected"
    % (len(result), "s" if len(result) > 1 else ""),
).execute()
fruits = inquirer.checkbox(
    message="Pick your favourites:",
    choices=question2_choice,
    validate=lambda result: len(result) >= 1,
    invalid_message="should be at least 1 selection",
    instruction="(select at least 1)",
).execute()
```

</details>

## Parameters

### message: `Union[Callable[[SessionResult], str], str]`

**REQUIRED**

The question message to display/ask the user.

When providing as a function, the current prompt session result will be provided as a parameter. If you are using the alternate syntax (i.e. `inquirer`), put a dummy parameter (`_`) in your function.

```python
from InquirerPy import inquirer

def get_message(_) -> str:
    message = "Name:"
    # logic ...
    return message

result = inquirer.checkbox(message=get_message, choices=[1, 2, 3]).execute()
```

### choices: `Union[List[Any], Callable[[SessionResult], List[Any]]]`

**REQUIRED**

A list of choice for user to select.

When providing as a function, the current prompt session result will be provided as a parameter. If you are using the alternate syntax (i.e. `inquirer`), put a dummy parameter (`_`) in your function.

#### choice: `Union[Any, Dict[Any, Any]]`

Each choice can be either any value that have a string representation (e.g. can `str(value)`), or it can be a dictionary which consists of the following keys.

- name: (Any) The display name of the choice, user will be able to see this value.
- value: (Any) The value of the choice, can be different than the `name`, user will not be able to see this value.
- enabled: (bool) This will determine if the choice is in an selected state or not.

Choice can also be a `Separator` instance, which can yields visual effect of separating groups of choices. Visit the [documentation](https://github.com/kazhala/InquirerPy/wiki/Misc#separator) on `Separator`
for more details.

### default: `Any`

The default value of the prompt. This will be used to determine where the current highlighted choice is. It can be either a value or a callable.

When providing as a function, the current prompt session result will be provided as a parameter. If you are using the alternate syntax (i.e. `inquirer`), put a dummy parameter (`_`) in your function.

The default value for `checkbox` can be three types of value:

- choice: (Any) value can also just be a choice if the choice is not in a dictionary form.
- chocie["value"]: (Any) if providing as a dictionary, default value should match one of the `choice["value"]`.

### style: `InquirerPy`

> If you are suing classic syntax (i.e. `style`), there's no need to provide this value since `prompt` already sets the style, unless you would like to apply different style for different question.

An `InquirerPyStyle` instance. Use `get_style` to retrieve an instance, reference [Style](https://github.com/kazhala/InquirerPy/wiki/Style) documentation for more information.

### vi_mode: `bool`

> If you are suing classic syntax (i.e. `prompt`), there's no need to provide this value since `prompt` already sets sets this value, unless you would like to apply `vi_mode` to specific questions.

Enable `vim` keybindings for the `checkbox` prompt. It will change the up navigation from `ctrl-p/up` to `k/up` and down navigation from `ctrl-n/down` to `j/down`.
Checkout [Keybindings](https://github.com/kazhala/InquirerPy/wiki/Keybinding) documentation for more information.

### qmark: `str`

The question mark symbol to display in front of the question. By default, the qmark is `?`.

```sh
? Question1
? Question2
```

### pointer: `str`

> In `PyInquirer` checkbox, this is known as `pointer_sign`.

The pointer symbol which indicates the current selected choice. Reference [Style](https://github.com/kazhala/InquirerPy/wiki/Style) for detailed information on prompt components.

The default symbol for `checkbox` is a unicode char `❯`.

```sh
? Question: █
❯ ⬢ Sydney
  ⬡ Singapore
  ⬡ USA
  ⬡ China
```

### enabled_symbol: `str`

> In `PyInquirer` checkbox, this is known as `selected_sign`.

This parameter controls how the checkbox should look like when they are ticked.

The default value is a unicode char `⬢`.

```sh
? Question: █
❯ ⬢ Sydney
  ⬡ Singapore
```

### disabled_symbol: `str`

> In `PyInquirer` checkbox, this is known as `unselected_sign`.

This parameter controls how the checkbox should look like when are not ticked.

The default value is a unicode char `⬡`.

### instruction: `str`

Optionally provide some instruction to the user such as navigation keybindings or
how many choices they should select. This will be displayed right after the question message in the prompt.

### transformer: `Callable[[str], Any]`

A callable to transform the result. This is visual effect only, meaning it doesn't affect
the returned result, it only changes the result displayed in the prompt.

**Note: `filter` function won't affect the answer passed into `transformer`, `transformer` actually run before the `filter` function.**

```python
result = inquirer.list(
    message="Select one:", choices=[1, 2, 3], default=2
).execute()  # UI -> ? Select one: 2
result = inquirer.list(
    message="Select one:",
    choices=[1, 2, 3],
    default="2",
    transformer=lambda result: result * 2,
).execute()  # UI -> ? Select one: 4
```

### filter: `Callable[[str], Any]`

A callable to filter the result. Different than the `transformer`, this affects the actual
returned result but doesn't affect the visible prompt content.

```python
result = inquirer.list(
    message="Select one:", choices=[1, 2, 3], default=2
).execute()  # result = 2
result = inquirer.list(
    message="Select one:",
    choices=[1, 2, 3],
    default="2",
    filter=lambda result: result * 2,
).execute()  # result = 4
```
