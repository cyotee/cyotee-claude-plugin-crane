---
description: Validate code style against Crane conventions. Usage: /check-style [file-or-directory]
---

# Validate Code Style

Check Crane contracts for compliance with code style conventions.

**Arguments provided:** $ARGUMENTS

## Arguments

- If a file path is provided, check that specific file
- If a directory is provided, check all `.sol` files in that directory
- If no argument, check the current directory

## Style Rules

### Naming Conventions

| Pattern | Expected | Example |
|---------|----------|---------|
| Function parameters | Trailing underscore | `owner_`, `amount_` |
| Internal Repo functions | Leading underscore | `_isOperator()`, `_layout()` |
| Guard functions | `_onlyXxx()` | `_onlyOwner()`, `_onlyOperator()` |
| Modifiers | `onlyXxx` | `onlyOwner`, `onlyOperator` |
| Storage param | `layout` | `Storage storage layout` |
| Storage slot constant | `STORAGE_SLOT` | `bytes32 internal constant STORAGE_SLOT` |

### Storage Slot Naming

- Crane core: `"crane.{domain}.{feature}"`
- Protocols: `"protocols.{category}.{protocol}.{version}.{feature}"`
- EIPs: `"eip.erc.{number}"`

### File Organization

1. SPDX license identifier
2. Pragma statement
3. Imports (grouped by source)
4. Interface definitions
5. Contract/Library

### Function Order

1. Constructor
2. Receive
3. Fallback
4. External
5. Public
6. Internal
7. Private

### Section Headers

Major sections should use 78-character headers:
```solidity
/* -------------------------------------------------------------------------- */
/*                             Section Name                                   */
/* -------------------------------------------------------------------------- */
```

### Critical Rules

- **No viaIR**: Must not have `via_ir = true` in foundry.toml
- **Structs for stack depth**: Complex functions should use parameter structs

## Execution Steps

1. **Find files to check**:
   ```
   Glob for *.sol files in the specified path
   ```

2. **For each file**, check:
   - Parameter naming (trailing underscore)
   - Internal function naming (leading underscore)
   - Storage slot constant naming
   - Storage slot value format
   - Import grouping
   - Section headers presence

3. **Check foundry.toml** (if exists):
   - Verify `via_ir = false` or not present

4. **Report findings**:

## Output Format

```
Checking: contracts/access/operable/OperableRepo.sol

[check] Parameter naming: All 15 parameters use trailing underscore
[check] Internal functions: All 8 functions use leading underscore
[check] Storage slot: Uses correct naming pattern
[cross] Function 'setValue': parameter 'value' missing trailing underscore
[cross] Missing section header for "Guard Functions"

Checking: foundry.toml

[check] via_ir: Not enabled (correct)

Summary:
- Files checked: 1
- Errors: 2
- Warnings: 0
```

## Common Issues

| Issue | Resolution |
|-------|------------|
| Missing `_` suffix | Rename parameter from `value` to `value_` |
| Missing `_` prefix | Rename internal function from `isValid` to `_isValid` |
| Wrong slot format | Use `"crane.feature.name"` format |
| viaIR enabled | Remove `via_ir = true` from foundry.toml |
| Stack too deep | Refactor using structs instead of enabling viaIR |

## Quick Fixes

For parameter naming, suggest:
```solidity
// Before
function transfer(address to, uint256 amount) external {

// After
function transfer(address to_, uint256 amount_) external {
```

For internal functions:
```solidity
// Before
function isOperator(address query) internal view {

// After
function _isOperator(address query_) internal view {
```
