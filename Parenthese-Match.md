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

```python

class Solution:
    def longestValidParentheses(self, s):
        """
        :type s: str
        :rtype: int
        """
        

        

            
        length = 0
        
        #for i in range(len(s)):
        #    length = max(length, self.getValidLength(s[i:]))
        
        length = self.getValidLength(s)
        
        return length
        
    def getValidLength(self, s):
        stack = []
        length = 0
        begin = -1
        
        for i in range(len(s)):
            if s[i] == '(':
                stack.append(i)
            elif s[i] == ')':
                if len(stack) == 0:
                    begin = i
                else:
                    stack.pop()
                    if len(stack) == 0:
                        length = max(length, i - begin)
                    else:
                        length = max(length, i - stack[len(stack) - 1])
                    
            
        
        return length

```

