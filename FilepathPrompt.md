An input prompt with pre-built filepath completion.

```python
class FilePathPrompt(InputPrompt):
    def __init__(
        self,
        message: Union[str, Callable[[Dict[str, Any]], str]],
        style: InquirerPyStyle = None,
        vi_mode: bool = False,
        default: Union[str, Callable[[Dict[str, Any]], str]] = "",
        qmark: str = "?",
        multicolumn_complete: bool = False,
        validate: Union[Callable[[str], bool], Validator] = None,
        invalid_message: str = "Invalid input",
        only_directories: bool = False,
        only_files: bool = False,
        transformer: Callable[[str], Any] = None,
        filter: Callable[[Any], Any] = None,
        **kwargs,
    ) -> None:
```

## Example

![demo](https://kazhala-public-shit.s3-ap-southeast-2.amazonaws.com/InquirerPy/filepath.gif)

<details>
  <summary>Classic Syntax (PyInquirer)</summary>

```python
from pathlib import Path
from InquirerPy import prompt
from InquirerPy.validator import PathValidator

questions = [
    {
        "type": "filepath",
        "message": "Enter file to upload:",
        "name": "location",
        "default": str(Path.cwd()),
        "validate": PathValidator(is_file=True, message="Input is not a file"),
        "only_files": True,
    },
    {
        "type": "filepath",
        "message": "Enter path to download:",
        "validate": PathValidator(is_dir=True, message="Input is not a directory"),
        "name": "destination",
        "only_directories": True,
    },
]

result = prompt(questions)
```

</details>

<details>
  <summary>Alternate Syntax</summary>

```python
from pathlib import Path
from InquirerPy import inquirer
from InquirerPy.validator import PathValidator

src_path = inquirer.filepath(
    message="Enter file to upload:",
    default=str(Path.cwd()),
    validate=PathValidator(is_file=True, message="Input is not a file"),
    only_files=True,
).execute()
dest_path = inquirer.filepath(
    message="Enter path to download:",
    validate=PathValidator(is_dir=True, message="Input is not a directory"),
    only_directories=True,
).execute()
```

</details>
