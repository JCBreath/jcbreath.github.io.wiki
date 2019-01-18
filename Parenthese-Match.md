USE STACK

```python
stack = []

if char == '(':
    stack.append(0)
elif char == ')':
    # example: ())
    if len(stack) != 0:
        stack.pop()
    return -1

# example: (())
if len(stack) == 0:
    return 0
# example: (((()
else:
    return -1

```

