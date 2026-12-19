# AI Developer Smoke Test

A deliberately small Python calculator project used to test the AI Developer workflow.

The project contains one intentional bug: `multiply(a, b)` currently returns the wrong result. The agent's task is to find and fix it without changing the public function names.

## Run tests

```bash
python -m unittest discover -s tests -v
```
