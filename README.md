# Clean Code Bot

A Python CLI that reads a local source code file, sends it to an LLM running on Ollama, and returns a refactoring proposal focused on SOLID principles and technical documentation.

## Requirements

- Python 3.10+
- Docker and Docker Compose

## Project Structure

```text
.
├── README.md
├── main.py
├── code.py
├── docker-compose.yml
└── requirements.txt
```

## Configured Model

The project is currently configured to use:

```text
qwen2.5-coder:3b
```

## Run

### Start the services Ollama with Docker

```bash
docker compose up -d
```

### Check Downloaded Models

```bash
curl http://localhost:11434/api/tags
```

### Start the Project

First, install the dependencies:

```bash
pip install -r requirements.txt
```

add the code you need to analyze in code.py:
- file: `code.py`

Then run:

```bash
python main.py
```

## Example:

### Code input

```python
class Calculator:
    def add(self, a, b):
        result = a + b
        print("Result is:", result)
        return result

calc = Calculator()
calc.add(2, 3)
```

### Code output

```python
class Calculator:
    def add(self, a, b):
        """Calculate and return the sum of two numbers."""
        result = a + b
        return result

    def print_result(self, result):
        """Print the calculated result."""
        print("Result is:", result)

def main():
    calc = Calculator()
    result = calc.add(2, 3)
    calc.print_result(result)

if __name__ == "__main__":
    main()
```