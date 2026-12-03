# Setting Up the Python Development Environment

## Python Installation

A standard Python installation includes the following core components:

- **Python Interpreter**: The program that executes Python code. The default implementation is `CPython`.
- **Package Manager**: `pip`, used to install and manage third-party packages.
- **Standard Library**: Built-in modules such as `os`, `sys`, `urllib`, `pathlib`, etc.
- **Interactive Interpreter**: `REPL` (Read-Eval-Print Loop), which allows you to execute Python code interactively.

### Python Distributions and Implementations

Python has multiple distributions and implementations, each designed for different use cases.

- **Official Python (CPython)**: The standard implementation of Python, written in C. It is the most widely used implementation, has the largest ecosystem, and is the default choice for general-purpose development. Standard builds use the GIL (Global Interpreter Lock).

- **ActivePython**: A commercial Python distribution based on CPython, designed for enterprise environments. It provides additional tooling and package management capabilities.

- **Anaconda**: A comprehensive Python distribution designed for data science and scientific computing. It includes a large collection of data analysis, machine learning, and AI libraries. Its installation size is relatively large, making it suitable for users who need an all-in-one data science environment.

- **Miniconda**: A lightweight version of Anaconda that provides Python and the `conda` package manager without a large collection of preinstalled packages. It offers a flexible way to manage Python environments and dependencies.

- **Miniforge**: A free and open-source conda distribution maintained by the conda-forge community. It uses conda-forge as its default package channel and is a popular alternative to Anaconda and Miniconda.

- **Mambaforge**: A former Miniforge-based distribution that bundled the `mamba` package manager for faster dependency resolution and installation. It has been superseded by Miniforge, which now provides mamba support.

- **Cinder**: A performance-optimized CPython fork developed by Meta. It includes runtime and garbage collection optimizations for long-running services and low-latency applications. It is primarily designed for Meta's internal infrastructure rather than general-purpose development.

- **Free-threaded CPython**: An alternative CPython build that supports running without the GIL, enabling true parallel execution across multiple threads. Available since Python 3.13, it is particularly relevant to multi-core workloads. However, compatibility with third-party packages and C extensions may vary.

- **PyPy**: An alternative Python implementation featuring JIT (Just-In-Time) compilation. It can significantly improve the performance of certain Python workloads compared with CPython, although compatibility with some C extension packages may be limited.

- **Jython**: A Python implementation designed to run on the JVM (Java Virtual Machine). It provides access to Java libraries and is useful for Java ecosystem integration. Its Python version compatibility and support for native C extensions differ from CPython.

- **IronPython**: A Python implementation built for the .NET ecosystem. It provides integration with C# and .NET libraries and is useful for applications that need to work within the .NET environment.

- **GraalPython / GraalPy**: A Python implementation based on GraalVM. It provides JIT compilation and interoperability with Java and other programming languages.

- **Stackless Python**: A CPython-based implementation featuring lightweight microthreads (tasklets). It is designed for applications involving large numbers of concurrent lightweight tasks.

- **MicroPython**: A lightweight implementation of Python designed for microcontrollers and embedded IoT devices. It has a small footprint and low memory requirements.

**Recommendation:** For general-purpose Python development, especially AI Agent development, use the official CPython implementation unless you have a specific reason to choose another implementation.

### pyenv

It is recommended to use `pyenv` to manage multiple Python versions.

A Python version manager allows you to install and switch between different Python versions without manually managing installation directories or environment variables.

Note that Windows uses a separate implementation called `pyenv-win`.

### Installing pyenv on macOS

On macOS, Homebrew is the recommended way to install `pyenv`.

```shell
# Install dependencies required for building Python
brew install zstd openssl readline xz zlib

# Install pyenv
brew install pyenv

# Verify installation
pyenv --version
```

No additional download mirror configuration is normally required. `pyenv` uses its standard download sources.

### Installing pyenv-win on Windows

Windows uses `pyenv-win`, a Windows-compatible implementation of pyenv.

Open PowerShell and run the following commands:

```powershell
# Allow locally executed PowerShell scripts
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

# Download the pyenv-win installer
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"

# Run the installer
.\install-pyenv-win.ps1
```

After installation, close and reopen your terminal.

Verify the installation:

```powershell
# Check the installed pyenv-win version
pyenv --version

# List available Python versions
pyenv install -l
```

If the `pyenv` command is not recognized, check that the following directories are included in your user `PATH` environment variable:

```text
%USERPROFILE%\.pyenv\pyenv-win\bin
%USERPROFILE%\.pyenv\pyenv-win\shims
```

You can configure these paths through:

**This PC → Properties → Advanced system settings → Environment Variables → User variables → Path**

If you use Git Bash, you may also need to add the following configuration to `~/.bash_profile`:

```bash
export PATH="$HOME/.pyenv/pyenv-win/bin:$PATH"
export PATH="$HOME/.pyenv/pyenv-win/shims:$PATH"
```

Restart Git Bash after making the changes.

**Note:** The standard `pyenv` implementation for macOS/Linux and `pyenv-win` have different installation and configuration mechanisms. Follow the Windows-specific documentation when using `pyenv-win`.

Official installation guide:

https://pyenv-win.github.io/pyenv-win/docs/installation.html

### Using pyenv

The following commands illustrate the common pyenv workflow.

```shell
# List all available Python versions
pyenv install --list

# Search for Python 3.14 versions
# Git Bash / macOS / Linux
pyenv install --list | grep "3.14"

# Install a specific Python version
pyenv install 3.14.1

# Uninstall a specific Python version
pyenv uninstall 3.14.1

# List installed Python versions
pyenv versions

# Check the currently active Python version
pyenv version

# Set the global Python version
pyenv global 3.14.1

# Set the local Python version for the current directory
pyenv local 3.14.1

# Set the Python version for the current terminal session
# (temporary)
pyenv shell 3.14.1
```

**Windows users:** With `pyenv-win`, use `pyenv install -l` to list available versions. To filter the results in PowerShell, use:

```powershell
pyenv install -l | Select-String "3.14"
```

In Git Bash or Command Prompt, you can use:

```bash
pyenv install -l | findstr 3.14
```

For more information, refer to the official documentation:

- [pyenv](https://github.com/pyenv/pyenv)
- [pyenv-win](https://github.com/pyenv-win/pyenv-win)

## Hello World

Let's write and run your first Python program.

1. Create a new text file and enter the following code:

   ```python
   print("Hello, World!")
   ```

2. Save the file as `hello.py`.

3. Open a terminal and navigate to the directory containing the file.

4. Run the following command:

   ```shell
   python hello.py
   ```

If everything is configured correctly, you should see:

```text
Hello, World!
```

Congratulations! You've successfully run your first Python program.

## IDE (Integrated Development Environment)

There are two popular choices for Python development:

- [PyCharm](https://www.jetbrains.com/pycharm/): A dedicated Python IDE with extensive built-in support for Python development, including code completion, debugging, testing, and project management.

- [VS Code](https://code.visualstudio.com/download): A lightweight, general-purpose code editor. Python development capabilities can be added through extensions, making it a flexible tool for multiple programming languages.

Ultimately, either choice is fine.

This course uses `VS Code` for the following reasons:

1. **Consistency across the full stack**: Using the same editor for different development tasks helps reduce context switching and cognitive overhead.
2. **AI Coding support**: The VS Code ecosystem offers extensive integration with AI coding assistants and development tools.
3. **Lightweight and efficient**: It starts quickly and runs smoothly, even on computers with relatively limited hardware resources.

### VS Code Extensions

After installing `VS Code`, install the following extensions:

- **Python**

  Provides Python language support, including syntax highlighting, code completion, debugging, execution, and virtual environment detection. **The most essential extension.**

- **Code Runner**

  Allows you to execute code snippets directly from the editor with a single click or keyboard shortcut, without manually entering terminal commands. Convenient for beginners.

- **Black Formatter**

  Automatically formats Python code using the Black code formatter, helping maintain a consistent coding style.

- **Chinese (Simplified)**

  Translates the VS Code interface into Simplified Chinese, making it more beginner-friendly for Chinese-speaking users. This extension is optional.

### VS Code Configuration

**Code Runner configuration**

Add the following configuration to your VS Code `settings.json`:

```json
{
    "code-runner.executorMap": {
        // ...
        // Use the Python executable available in your PATH
        "python": "python -u"
    }
}
```

If you use `pyenv` or `pyenv-win`, make sure the selected Python interpreter is available through your terminal's `PATH`.

**Automatic code formatting**

Add the following configuration to `settings.json`:

```json
{
    "editor.formatOnSave": true,
    "[python]": {
        "editor.defaultFormatter": "ms-python.black-formatter",
        "editor.tabSize": 4,
        "editor.insertSpaces": true
    }
}
```

With this configuration, VS Code automatically formats your Python code whenever you save a file.

**Note:** The Python extension and Code Runner are separate tools. Code Runner may use the Python executable found in your `PATH` rather than the interpreter selected through the Python extension. For project-specific development, you can also use the Python extension's **Run Python File** command to run code with the selected interpreter.

## Assignment

Complete the following tasks:

1. Set up your Python development environment.
2. Install and configure VS Code for Python development.
3. Create a `hello.py` file that prints `Hello, World!`.
4. Run the program successfully from the terminal.