---
description: Validate NatSpec documentation and include-tags in Crane contracts. Usage: /check-natspec [file-or-directory]
---

# Validate NatSpec Documentation

Check Crane contracts for proper NatSpec documentation and AsciiDoc include-tags.

**Arguments provided:** $ARGUMENTS

## Arguments

- If a file path is provided, check that specific file
- If a directory is provided, check all `.sol` files in that directory
- If no argument, check the current directory

## Validation Rules

### Include-Tags

1. **Tag format**: `// tag::Name[]` and `// end::Name[]`
2. **Tag matching**: Opening and closing tags must match exactly
3. **No extra spaces**: No spaces inside `[]`
4. **Tag coverage**: Public functions, events, and errors should have tags

### Custom Tags

For **functions**:
- `@custom:signature` - Must match actual function signature
- `@custom:selector` - Must be correct bytes4 selector

For **errors**:
- `@custom:signature` - Must match actual error signature
- `@custom:selector` - Must be correct bytes4 selector

For **events**:
- `@custom:signature` - Must match actual event signature
- `@custom:topiczero` - Must be correct bytes32 hash (NOT selector)

For **interfaces**:
- `@custom:interfaceid` - Must be correct bytes4 interface ID

### Standard NatSpec

- `@notice` - Required for public/external functions
- `@param` - Required for each parameter
- `@return` - Required for functions with return values
- `@dev` - Optional but recommended for complex logic

## Execution Steps

1. **Find files to check**:
   ```
   Glob for *.sol files in the specified path
   ```

2. **For each file**:
   - Read the file content
   - Check for include-tag pairs (opening/closing match)
   - Check for orphaned tags
   - Verify custom tag values using `cast sig` and `cast keccak`

3. **Verify selectors** (if Bash is available):
   - For each `@custom:selector`, verify with `cast sig "signature"`
   - For each `@custom:topiczero`, verify with `cast keccak "signature"`

4. **Report findings**:

## Output Format

```
Checking: contracts/access/operable/OperableRepo.sol

[check] Include-tags: 12 pairs found, all matched
[check] Functions: 8 documented with @custom:signature and @custom:selector
[check] Events: 2 documented with @custom:topiczero
[cross] Error NotOperator: @custom:selector 0x12345678 should be 0x7a5a2f72
[cross] Missing @param for 'amount_' in transfer()

Summary:
- Files checked: 1
- Errors: 2
- Warnings: 0
```

## Common Issues

| Issue | Resolution |
|-------|------------|
| Mismatched tags | Ensure `// tag::X[]` has matching `// end::X[]` |
| Wrong selector | Recalculate with `cast sig "signature"` |
| Wrong topiczero | Recalculate with `cast keccak "signature"` |
| Missing @param | Add `@param name_ Description` |
| Events with @custom:selector | Events use `@custom:topiczero`, not selector |

## Tips

Suggest the user run:
```bash
# Compute function selector
cast sig "transfer(address,uint256)"

# Compute event topic0
cast keccak "Transfer(address,address,uint256)"
```
