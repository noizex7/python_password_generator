# Password Generator

Simple interactive script that creates randomized passwords with a mix of letters, numbers, and symbols. You decide how many of each character type to include, and the script shuffles the result for better randomness.

## Requirements

- Python 3.x (only uses standard library `random`)

## Usage

```bash
python3 password_generator.py
```

When prompted, enter the desired counts for letters, numbers, and symbols. The generator builds a password with those parameters, shuffles the characters, and prints the final string.

## Notes

- All inputs must be integers; invalid values raise a `ValueError`.
- You can tweak the `letters`, `numbers`, or `symbols` lists in `password_generator.py` to adjust the character set.
