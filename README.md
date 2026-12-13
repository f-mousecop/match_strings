# match_strings

A lightweight Bash command-line util for performing literal, case-sensitive string comparisons.

1. [Usage](#usage)
2. [Special Characters and Shell Expansion](#special-characters-and-shell-expansion)
3. [Exit Codes](#exit-codes)
4. [Usage in Other Scripts](#usage-in-other-scripts)
5. [Security Considerations](#security-considerations)
6. [LICENSE](#license)

---

## Features

- Exact, case-sensitive string comparison
- Command-line argument and interactive input modes
- Support for empty strings, whitespace, and special chars
- Exit codes for scripting and automation
- No external dependencies beyond Bash

## Requirements

- Bash
- Bash-compatible environment, such as:
    - Linux
    - macOS
    - Windows (WSL, Git Bash, MSYS2, Cygwin)

## Installation

Clone the repository:

```bash
git clone https://github.com/f-mousecop/match_strings.git
cd match_strings
```

Ensure script is executable:

```bash
chmod +x match_strings
```

Create symbolic link in your local executable directory to make the command accessible from anywhere:

```bash
mkdir -p ~/.local/bin
ln -s "$(pwd)/match_strings" ~/.local/bin/match_strings
```

Ensure ```~/.local/bin``` is included in your ```PATH```

Alternatively execute the script directly from the repo:

```bash
./match_strings
```

## Usage

```bash
match_strings [<string1> <string2>]
```

### Argument mode

Provide exactly two arguments to compare:

```bash
$ match_strings "hello" "hello"
Match

$ match_strings "hello" "world"
Do NOT match

$ match_strings "Hello" "hello"
Do NOT match

$ match_strings 12345 12345
Match

$ match_strings "hello world" "hello world"
Match

$ match_strings '' ''
Match
```

### Interactive mode

Run the command without args to enter interactive mode

```bash
$ match_strings
Enter first string: hello
Enter second string: hello
Match
```

Interactive mode accepts input literally, including whitespace, backslashes, and special shell chars.

```bash
$ match_strings
Enter first string: !@$! 
Enter second string: !@#@#
Do NOT match
```

## Special Characters and Shell Expansion

Command-line args are processed by the calling shell before they are passed to the script. Chars such as $, !, *, and backticks may be interpreted by the shell.

Use single quotes when comparing strings containing special chars:

```bash
$ match_strings '!@$!' '!@$!'
Match
```

Double quotes don't prevent all forms of shell expansion.

For example:

```bash
$ match_strings "$(echo hello)" "hello"
Match
```

Here the calling shell executes the command substitution before invoking ```match_strings```.

Interactive mode avoids this behavior by reading input directly:

```bash
$ match_strings
Enter first string: $(echo hello)
Enter second string: hello
Do NOT match
```

Command isn't executed and is treated as literal text.

## Exit Codes

Returns the following exit codes:

| Code | Description |
| --- | --- | 
| 0 | Strings match |
| 1 | Strings do not match |
| 2 | Invalid usage or unsuccessful input |

To inspect the exit code of the previous command:

```bash
$ match_strings "hello" "world"
Do NOT match

$ echo $?
1
```

## Usage in Other Scripts

The exit codes allow ```match_strings``` to be used in conditional statements and automation:

```bash
if match_strings "$expected" "$actual"; then
    echo "Verification unsuccessful"
else
    echo "Verification failed"
fi
```

---

> [!IMPORTANT]

## Security Considerations

`The script compares input as literal data and doesn't evaluate user-provided strings as shell commands. However, it can't prevent shell expansions or command substitutions performed by the calling shell before execution. 
Use single-quoted arguments or interactive mode when comparing literal strings containing special shell characters.`

## License

This project is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.
