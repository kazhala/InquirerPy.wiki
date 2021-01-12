A prompt to obtain user confirmation.

```python
class ConfirmPrompt(BaseSimplePrompt):
    def __init__(
        self,
        message: Union[str, Callable[[Dict[str, Any]], str]],
        style: InquirerPyStyle = None,
        default: Union[bool, Callable[[Dict[str, Any]], bool]] = False,
        qmark: str = "?",
        transformer: Callable[[str], Any] = None,
        filter: Callable[[Any], Any] = None,
        **kwargs
    ) -> None:
```

## Example

![demo](https://kazhala-public-shit.s3-ap-southeast-2.amazonaws.com/InquirerPy/confirm.gif)

<details open>
  <summary>Classic Syntax (PyInquirer)</summary>

```python
from InquirerPy import prompt

questions = [
    {
        "type": "confirm",
        "message": "Proceed?",
        "name": "proceed",
        "default": True,
    },
    {
        "type": "confirm",
        "message": "Require 1 on 1?",
        "when": lambda result: result["proceed"],
    },
    {
        "type": "confirm",
        "message": "Confirm?",
        "when": lambda result: result.get("1", False),
    },
]

result = prompt(questions)
```

</details>

<details open>
  <summary>Alternate Syntax</summary>

```python
from InquirerPy import inquirer

proceed, service, confirm = False, False, False
proceed = inquirer.confirm(message="Proceed?", default=True).execute()
if proceed:
    service = inquirer.confirm(message="Require 1 on 1?").execute()
if service:
    confirm = inquirer.confirm(message="Confirm?").execute()
```

</details>

## Parameters

### message: Union[str, Callable[[Dict[str, Any]], str]]

**REQUIRED**

The question message to display/ask the user.

When providing as a function, the current prompt session result will be provided as a parameter. If you are using the alternate syntax (i.e. `inquirer`), put a dummy parameter (`_`) in your function.

```python
from InquirerPy import inquirer

def get_message(_) -> str:
    message = "Name:"
    # logic ...
    return message

result = inquirer.confirm(message=get_message)
```

### style: InquirerPy

An `InquirerPyStyle` instance. Use `get_style` to retrieve an instance, reference [Style](https://github.com/kazhala/InquirerPy/wiki/Style) documentation for more information.

> If you are suing classic syntax (i.e. `style`), there's no need to provide this value since `prompt` already sets the style, unless you would like to apply different style for different question.

### default: Union[bool, Callable[[Dict[str, Any]], bool]]

Set the default value of the `confirm` prompt. This value should be a boolean, it will affect the UI of the prompt (`y/N` or `Y/n`). When pressing `Enter` without
pressing `y` or `n`, the default value will be used.

When providing as a function, the current prompt session result will be provided as a parameter. If you are using the alternate syntax (i.e. `inquirer`), put a dummy parameter (`_`) in your function.

### qmark: str

The question mark symbol to display in front of the question.

### transformer: Callable[[str], Any]

A callable to transform the result. This is visual effect only, meaning it doesn't affect
the returned result, it only changes the result displayed in the prompt.

**Note: `filter` function won't affect the answer passed into `transformer`, `transformer` actually run before the `filter` function.**

```python
result = inquirer.confirm(message="Confirm?", default=True).execute() # UI -> ? Confirm? Yes
result = inquirer.confirm(
    message="Confirm?", default=True, transformer=lambda result: str(result)
).execute() # UI -> ? Confirm? True
```

### filter: Callable[[str], Any]

A callable to filter the result. Different than the `transformer`, this affects the actual
returned result but doesn't affect the visible prompt content.

```python
result = inquirer.confirm(message="Confirm?", default=True).execute() # result = True
result = inquirer.confirm(
    message="Confirm?", default=True, filter=lambda result: str(result)
).execute() # result = "True"
```
