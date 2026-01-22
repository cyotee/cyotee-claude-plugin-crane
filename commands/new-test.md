---
name: new-test
description: Generate TestBase + Behavior library + test spec scaffold following Crane testing conventions
argument-hint: <InterfaceName>
allowed-tools:
  - Read
  - Write
  - Glob
  - Grep
---

# Generate New Test Scaffold

Generate a complete testing infrastructure for a Crane interface following the TestBase and Behavior library patterns.

## Arguments

The user provides an interface name (e.g., `IMyFeature` or `MyFeature`).

## Execution Steps

1. **Determine the interface**:
   - If user provides `IMyFeature`, use that
   - If user provides `MyFeature`, assume interface is `IMyFeature`
   - Search for the interface file to understand its functions

2. **Determine output directories**:
   - TestBase and Behavior go in `contracts/` next to the implementation
   - Test spec goes in `test/foundry/spec/` mirroring the contracts structure

3. **Generate the following files**:

### Behavior Library (`Behavior_I{FeatureName}.sol`)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

import {Test} from "forge-std/Test.sol";
import {Vm, VM_ADDRESS} from "forge-std/Vm.sol";
import {console} from "forge-std/console.sol";
import {I{FeatureName}} from "./interfaces/I{FeatureName}.sol";

library Behavior_I{FeatureName} {
    Vm constant vm = Vm(VM_ADDRESS);

    function _Behavior_I{FeatureName}Name() internal pure returns (string memory) {
        return type(Behavior_I{FeatureName}).name;
    }

    // expect_* functions - store expected values

    // isValid_* functions - compare expected vs actual

    // hasValid_* functions - validate against stored expectations
}
```

### TestBase (`TestBase_I{FeatureName}.sol`)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

import {Test} from "forge-std/Test.sol";
import {CraneTest} from "@crane/contracts/test/CraneTest.sol";
import {I{FeatureName}} from "./interfaces/I{FeatureName}.sol";
import {Behavior_I{FeatureName}} from "./Behavior_I{FeatureName}.sol";

abstract contract TestBase_I{FeatureName} is CraneTest {
    I{FeatureName} internal testSubject;

    function setUp() public virtual override {
        super.setUp();
        testSubject = _deploySubject();
    }

    // Virtual function - inheritors provide the subject under test
    function _deploySubject() internal virtual returns (I{FeatureName});

    // Virtual functions for expected values
    // function expectedValue() public view virtual returns (uint256);

    // Test functions using Behavior library
    // function test_I{FeatureName}_functionName() public {
    //     assertTrue(Behavior_I{FeatureName}.isValid_...(testSubject, expected, actual));
    // }
}
```

### Test Spec (`{FeatureName}.t.sol`)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

import {TestBase_I{FeatureName}} from "@crane/contracts/{path}/TestBase_I{FeatureName}.sol";
import {I{FeatureName}} from "@crane/contracts/{path}/interfaces/I{FeatureName}.sol";
import {{FeatureName}Facet} from "@crane/contracts/{path}/{FeatureName}Facet.sol";

contract {FeatureName}_Test is TestBase_I{FeatureName} {
    function _deploySubject() internal override returns (I{FeatureName}) {
        // Deploy via Diamond factory or directly
        // Return the deployed contract as I{FeatureName}
    }

    // Override expected value functions
    // function expectedValue() public view override returns (uint256) {
    //     return 100;
    // }

    // Additional tests specific to this implementation
}
```

4. **File placement**:
   ```
   contracts/{feature-path}/
   ├── Behavior_I{FeatureName}.sol
   └── TestBase_I{FeatureName}.sol

   test/foundry/spec/{feature-path}/
   └── {FeatureName}.t.sol
   ```

5. **Analyze the interface**:
   - Read the interface to identify functions to test
   - Generate appropriate `isValid_*` functions in Behavior library
   - Generate test functions in TestBase

## Output

Inform the user:
- Files created and their locations
- Functions to implement in each file
- How to run tests: `forge test --match-path test/foundry/spec/{path}/{FeatureName}.t.sol`
- Reference the crane-testing skill for pattern details
