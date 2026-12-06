# Repeating-Key XOR in Python
![Course: Intro to Cryptography](https://img.shields.io/badge/Course-Intro%20to%20Cryptography-gold?style=flat-square) ![Python Version](https://img.shields.io/python/required-version-toml?tomlFilePath=https%3A%2F%2Fraw.githubusercontent.com%2Fwdiz25%2Fxor_vigenere%2Fmain%2Fpyproject.toml&style=flat-square)

This project implements a basic repeating-key XOR cipher in Python and utilizes pytest to verify accuracy against known plaintext-ciphertext pairs and invalid inputs. The point of this project is to show that this cipher is not secure and should not be used outside of educational purposes. Additionally, keys provided through arguments are written to shell history. Check out the [analysis](ANALYSIS.md) for more info.

## How to Run

### Option A: uv (recommended)
uv installs the correct Python version and all dependencies automatically.
```
uv sync
uv run xor_vigenere.py
uv run pytest
```

### Option B: pip
The following instructions were tested on Kent State library computers and may not work for all devices. Using uv is the recommended method for running this program.
```
py install 3.14
py -3.14 -m venv .venv
.venv\Scripts\Activate.ps1
py -m pip install pytest
python xor_vigenere.py
py -m pytest
```
## Usage

### Generating a Key
Users can use the `keygen` command to generate a random hexadecimal key to use for encryption. The length of the key is measured in bytes.
```text
uv run xor_vigenere.py keygen --length <positive integer>
```

### Encrypting Text
To encrypt text, users must have previously generated an encryption key. The `encrypt` command accepts a hexadecimal key and a UTF-8 string.
```text
uv run xor_vigenere.py encrypt --key <hex> --text <UTF-8 string>
```

### Decrypting Text
To decrypt text, users must have a ciphertext and associated key in hexadecimal format. The command to perform this action is `decrypt`.
```text
uv run xor_vigenere.py decrypt --key <hex> --ciphertext <hex>
```