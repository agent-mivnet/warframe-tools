# Test PR — Automated Review Pipeline

This is a test file to verify the PR review watcher pipeline is working.

The automated review system should:
1. Detect this PR within 10 minutes
2. Run GPT-5.5 (required) and GLM-5.1 (best-effort) reviews
3. Post a review comment on this PR
4. Update the state file to mark this SHA as reviewed

This file can be deleted after the test is confirmed working.

## Sample Code for Review

```python
def calculate_damage(base: float, multiplier: float) -> float:
    """Calculate weapon damage."""
    return base * multiplier
```

## Security Check Item
- No secrets or credentials
- No auth changes
- No injection vectors
- No filesystem/network operations
- No dependency changes
- No data leakage
