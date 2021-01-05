# prompt

This page documents the param and usage of the `prompt` function.
Skip this page if you intend to use the alternate syntax `inquirer`.

`prompt` function resolves user provided list of questions and return the result.

```python
def prompt(
    questions: List[Dict[str, Any]],
    style: Dict[str, str] = None,
    vi_mode: bool = False,
    raise_keyboard_interrupt: bool = True,
    keybindings: Dict[str, List[Dict[str, Union[str, FilterOrBool]]]] = None,
    style_override: bool = False,
) -> Dict[str, Optional[Union[str, List[Any], bool]]]:
```

## Parameters

### questions: List[Dict[str, Any]]

A list of questions to ask.

#### question

A question object is a Python dictionary consisting of the following keys:

- type: (str) Type of the prompt. Possible values: `input`, `password`, `filepath`, `confirm`
  `list`, `rawlist`, `expand`, `checkbox`, `fuzzy`
- name: (Optional[str]) The key name to use when storing into the result dictionary. If not present,
  the question index within the list of questions will be used as the key name.
- message: (str, Callable[[Dict[str, Any]], str]) The question to print.
