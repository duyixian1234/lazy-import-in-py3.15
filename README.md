# Example for lazy import in Python 3.15


## Code

Lazy import a mod.py in main.py, then check the behavior.

```python
lazy import mod

print("Before call mod")

mod.greet()

print("After call mod")
```

## Usage

run main.py with uv

```bash
uv run python main.py
```

