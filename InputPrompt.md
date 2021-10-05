# This page is deprecated, documentation moved to: https://inquirerpy.readthedocs.io/

An input prompt to ask user for some text values. Use `ctrl-space` to force auto-completion popup if the `completer` is present.

```python
class InputPrompt(BaseSimplePrompt):
    def __init__(
        self,
        message: Union[str, Callable[[SessionResult], str]],
        style: InquirerPyStyle = None,
        vi_mode: bool = False,
        default: Union[str, Callable[[SessionResult], str]] = "",
        qmark: str = "?",
        completer: Union[Dict[str, Optional[str]], Completer] = None,
        multicolumn_complete: bool = False,
        multiline: bool = False,
        validate: Union[Callable[[str], bool], Validator] = None,
        invalid_message: str = "Invalid input",
        transformer: Callable[[str], Any] = None,
        filter: Callable[[str], Any] = None,
        **kwargs,
    ) -> None:
```

## Example

![demo](https://assets.kazhala.me/InquirerPy/InquirerPy-input.gif)

<details open>
  <summary>Classic Syntax (PyInquirer)</summary>

```python
from InquirerPy.resolver import prompt
from InquirerPy.validator import NumberValidator

questions = [
    {"type": "input", "message": "Enter your name:"},
    {
        "type": "input",
        "message": "Which company would you like to apply:",
        "completer": {
            "Google": None,
            "Facebook": None,
            "Amazon": None,
            "Netflix": None,
            "Apple": None,
            "Microsoft": None,
        },
        "multicolumn_complete": True,
    },
    {
        "type": "input",
        "message": "What's your salary expectation(k):",
        "transformer": lambda result: "%sk" % result,
        "filter": lambda result: int(result) * 1000,
        "validate": NumberValidator(),
    },
]

result = prompt(questions)
```

</details>

<details open>
  <summary>Alternate Syntax</summary>

```python
from InquirerPy import inquirer
from InquirerPy.validator import NumberValidator

name = inquirer.text(message="Enter your name:").execute()
company = inquirer.text(
    message="Which company would you like to apply:",
    completer={
        "Google": None,
        "Facebook": None,
        "Amazon": None,
        "Netflix": None,
        "Apple": None,
        "Microsoft": None,
    },
    multicolumn_complete=True,
).execute()
salary = inquirer.text(
    message="What's your salary expectation(k):",
    transformer=lambda result: "%sk" % result,
    filter=lambda result: int(result) * 1000,
    validate=NumberValidator(),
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

result = inquirer.text(message=get_message)
```

### style: `InquirerPy`

An `InquirerPyStyle` instance. Use `get_style` to retrieve an instance, reference [Style](https://github.com/kazhala/InquirerPy/wiki/Style) documentation for more information.

> If you are suing classic syntax (i.e. `style`), there's no need to provide this value since `prompt` already sets the style, unless you would like to apply different style for different question.

### vi_mode: `bool`

Enable `vim` keybindings for the `input` prompt. Its exactly the same as if you enable `vi_mode`
in bash/readline. Checkout [Keybindings](https://github.com/kazhala/InquirerPy/wiki/Keybinding) documentation for more information.

> If you are suing classic syntax (i.e. `prompt`), there's no need to provide this value since `prompt` already sets sets this value, unless you would like to apply `vi_mode` to specific questions.

### default: `Union[Callable[[SessionResult], str], str]`

Set the default value of the `input` prompt.

When providing as a function, the current prompt session result will be provided as a parameter. If you are using the alternate syntax (i.e. `inquirer`), put a dummy parameter (`_`) in your function.

### qmark: `str`

The question mark symbol to display in front of the question.

### completer: `Union[Dict[str, Optional[str]], Completer]`

Provide a `Completer` class or a dictionary of words to enable auto-completion of the prompt. Use `ctrl-space` to force auto-completion popup.
Below is a simple word dictionary completer.

```python
completer = {
    "hello": {
        "world": None
    },
    "foo": {
        "boo": None
    },
    "fizz": {
        "bazz": None
    }
}
```

For documentation of creating a complex `Completer` class, reference `prompt_toolkit` [documentation](https://python-prompt-toolkit.readthedocs.io/en/master/pages/asking_for_input.html#a-custom-completer)
and also checkout this [filepath](https://github.com/kazhala/InquirerPy/blob/master/InquirerPy/prompts/filepath.py) completion as a reference.

### multicolumn_complete: `bool`

Change the auto-completion UI to a multi column display, checkout the gif demo in this page.

### multiline: `bool`

Enable multiline edit. During this mode, pressing `Enter` won't finish the answer, it will only
create a new line. Use `ESC+Enter` to finish answering the question.

### validate: `Union[Callable[[str], bool], Validator]`

Provide the validator for this question. Checkout [Validator](https://github.com/kazhala/InquirerPy/wiki/Validator) documentation for full details.

### invalid_message: `str`

Configure the error message to display to the user when input does not meet compliance.

If the `validate` parameter is a `Validator` instance, then skip this parameter.

### transformer: `Callable[[str], Any]`

A callable to transform the result. This is visual effect only, meaning it doesn't affect
the returned result, it only changes the result displayed in the prompt.

**Note: `filter` function won't affect the answer passed into `transformer`, `transformer` actually run before the `filter` function.**

```python
result = inquirer.text(message="Name:", default="Kevin Zhuang")  # UI -> ? Name: Kevin Zhuang
result = inquirer.text(
    message="Name:",
    default="Kevin Zhuang",
    transformer=lambda result: result.replace(" ", ""),
)  # UI -> ? Name: KevinZhuang
```

### filter: `Callable[[str], Any]`

A callable to filter the result. Different than the `transformer`, this affects the actual
returned result but doesn't affect the visible prompt content.

```python
result = inquirer.text(message="Name:", default="Kevin Zhuang")  # result = "Kevin Zhuang"
result = inquirer.text(
    message="Name:",
    default="Kevin Zhuang",
    filter=lambda result: result.replace(" ", ""),
)  # result = "KevinZhuang"
```
