# InquirerPy

`InquirerPy` is a Python port of the infamous [Inquirer.js](https://github.com/SBoudrias/Inquirer.js/) (A collection of common interactive command line user interfaces).
This project is a re-implementation of the [PyInquirer](https://github.com/CITGuru/PyInquirer) project, with bug fixes of known issues, new prompts, backward compatible APIs
as well as more customization options.

## Install

`InquirerPy` require Python3.7+.

```sh
pip3 install InquirerPy
```

## Basic Usage

## Detailed Usage

- Style
- Keybinding
- Validator
- Prompts
  - ConfirmPrompt
  - InputPrompt
  - SecretPrompt
  - FilepathPrompt
  - ListPrompt
  - RawlistPrompt
  - ExpandPrompt
  - CheckboxPrompt
  - FuzzyPrompt

Above links are also available on the sidebar ⟶ ⟶ ⟶

## Running Examples

> You could also just copy the code snippet from documentation and run locally.

1. Clone the repository

   ```sh
   git clone https://github.com/kazhala/InquirerPy.git
   cd InquirerPy
   ```

2. Create a Virtual Environment (Optional)

   ```sh
   python -m venv venv
   source venv/bin/activate
   ```

3. Install dependencies

   ```sh
   pip install -r requirements.txt
   ```

4. View all available examples

   ```sh
   ls examples/example_*.py
   ```

   **Note: the `example_demo.py` is not available to run unless you install `boto3` and setup AWS credentials.**

5. Edit and run any examples of your choice

   ```sh
   python -m examples.example_rawlist
   python -m examples.example_pizza
   ```
