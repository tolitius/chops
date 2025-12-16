# set youself up for Python (Mac)

## 1. install homebrew

this is the package manager for macOS<br/>
it allows you to easily install and manage any software (such as Python and many other) from the command line

Open Terminal and run:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow the prompts. When done, run the commands it tells you to add brew to your path.

Verify:
```bash
brew --version
```

## 2. install python

```bash
brew install python
```

This installs Python 3 and pip (Python's package manager).

Verify:
```bash
python3 --version
pip3 --version
```

## 3. install VS Code

```bash
brew install --cask visual-studio-code
```

Or download from: https://code.visualstudio.com/

## 4. set up VS Code for Python

1. Open VS Code
2. Go to Extensions (⌘+Shift+X)
3. Search "Python" and install the one by Microsoft
4. Also install "Pylance" (usually installs automatically with Python extension)

## 5. configure terminal to use python3 by default (optional)

Add to your `~/.zshrc`:
```bash
alias python=python3
alias pip=pip3
```

Then reload:
```bash
source ~/.zshrc
```

## 6. test it

Create a file called `hello.py`:
```python
print("hello world!")
```

Run it:
```bash
python3 hello.py
```

Or in VS Code:
1. Open `hello.py`
2. Click the play button (top right) or press `Ctrl+Shift+D` then Run

## 7. useful extras

```bash
# upgrade pip
pip3 install --upgrade pip

# install common packages later as needed
pip3 install requests  # for HTTP requests
pip3 install pandas    # for data work
```

## troubleshooting

**"command not found: python3"**
→ Close and reopen Terminal, or run `source ~/.zshrc`

**VS Code doesn't recognize Python**
→ Open Command Palette (⌘+Shift+P) → "Python: Select Interpreter" → choose the homebrew Python

**Permission errors with pip**
→ Use `pip3 install --user <package>` or set up a virtual environment
