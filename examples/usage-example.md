# Usage example

```python
from spam_hunter import SpamHunter

client = SpamHunter(api_key="your-key")
result = client.check("This is a test message")
print(result.probability)
```

This shows a basic check for spam probability.
