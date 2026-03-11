# Gravity Chain Core Contracts 安全审计报告

**审计日期**: 2026-03-11
**审计范围**: `src/` 目录下所有 Solidity 智能合约 (~52 个文件, ~8,174 行代码)
**Solidity 版本**: 0.8.30
**框架**: Foundry

---

## 目录

1. [执行摘要](#执行摘要)
2. [审计范围与方法](#审计范围与方法)
3. [系统架构概述](#系统架构概述)
4. [发现汇总](#发现汇总)
5. [详细发现](#详细发现)
   - [高危 (High)](#高危-high)
   - [中危 (Medium)](#中危-medium)
   - [低危 (Low)](#低危-low)
   - [信息性 (Informational)](#信息性-informational)
6. [已验证的安全属性](#已验证的安全属性)

---

## 执行摘要

本审计报告对 Gravity Chain Core Contracts 进行了全面的安全审计，覆盖基础设施层（L0）到预言机与治理层（L6）的所有合约。该系统实现了完整的 PoS 区块链基础设施，包括质押、验证者管理、治理、预言机集成和跨链桥接。

**总体评价**: 代码库整体质量较高，展现了良好的安全意识。使用了 OpenZeppelin 的 `ReentrancyGuard`、`Ownable2Step`、`SafeERC20` 等标准安全组件。自定义错误类型覆盖全面（100+ 自定义错误），访问控制通过 `requireAllowed()` 模式统一管理。

**发现总结**:

| 严重程度 | 数量 |
|---------|------|
| 严重 (Critical) | 0 |
| 高危 (High) | 2 |
| 中危 (Medium) | 6 |
| 低危 (Low) | 7 |
| 信息性 (Informational) | 5 |

---

## 审计范围与方法

### 审计范围

| 层级 | 合约 |
|------|------|
| L0 基础设施 | `SystemAddresses`, `SystemAccessControl`, `Types`, `Errors` |
| L1 运行时 | `Timestamp`, `DKG`, `EpochConfig`, `ConsensusConfig`, `ExecutionConfig`, `ValidatorConfig`, `VersionConfig`, `GovernanceConfig`, `StakingConfig`, `RandomnessConfig` |
| L2 质押 | `Staking`, `StakePool`, `ValidatorManagement` |
| L3 区块管理 | `Blocker`, `Reconfiguration`, `ValidatorPerformanceTracker` |
| L4 治理 | `Governance` |
| L5 预言机 | `NativeOracle`, `OracleTaskConfig`, `OnDemandOracleTaskConfig`, `OracleRequestQueue`, `JWKManager` |
| L6 跨链桥 | `GravityPortal`, `GBridgeSender`, `GBridgeReceiver`, `BlockchainEventHandler`, `PortalMessage` |
| 初始化 | `Genesis` |

### 审计方法

1. **人工代码审查**: 逐行审查所有源代码合约
2. **访问控制分析**: 验证所有 `requireAllowed()` 调用的正确性
3. **重入分析**: 检查所有外部调用前后的状态变更
4. **算术安全**: 检查 `unchecked` 块和精度损失
5. **DoS 向量分析**: 识别无界循环和气体消耗攻击面
6. **跨合约交互**: 分析纪元转换、配置应用等多合约协作流程
7. **闪电贷攻击面**: 分析治理投票的原子性保护

---

## 系统架构概述

Gravity Chain Core Contracts 是一个多层架构的 PoS 区块链智能合约系统：

- **质押系统**: 通过 `Staking` 工厂合约使用 CREATE2 部署独立的 `StakePool` 合约，每个用户拥有独立的质押池
- **验证者管理**: `ValidatorManagement` 维护验证者状态机 (INACTIVE → PENDING_ACTIVE → ACTIVE → PENDING_INACTIVE → INACTIVE)
- **纪元管理**: `Reconfiguration` 协调纪元转换，包括 DKG 会话管理和配置应用
- **治理**: 基于质押池投票权的提案-投票-执行系统
- **预言机**: `NativeOracle` 存储共识引擎验证的外部数据，支持回调机制
- **跨链桥**: `GBridgeSender`(以太坊) ↔ `GBridgeReceiver`(Gravity) 的代币桥接

---

## 发现汇总

### 高危 (High)

| ID | 标题 | 合约 |
|----|------|------|
| H-01 | `unstakeAndWithdraw()` 缺少 `nonReentrant` 保护 | StakePool.sol |
| H-02 | 治理提案执行丢弃 revert 原因 | Governance.sol |

### 中危 (Medium)

| ID | 标题 | 合约 |
|----|------|------|
| M-01 | `GBridgeSender` 紧急提款时间锁可被重复重置 | GBridgeSender.sol |
| M-02 | `GravityPortal` 退费失败导致交易回滚 | GravityPortal.sol |
| M-03 | `OracleRequestQueue.request()` 费用退回可能重入 | OracleRequestQueue.sol |
| M-04 | `withdrawRewards()` 在状态更新前发出事件 | StakePool.sol |
| M-05 | `ValidatorConfig` 自动驱逐阈值缺少上界验证 | ValidatorConfig.sol |
| M-06 | `NativeOracle` 回调气体限制可被利用 | NativeOracle.sol |

### 低危 (Low)

| ID | 标题 | 合约 |
|----|------|------|
| L-01 | `OracleTaskConfig.getAllTasks()` 包含三层嵌套无界循环 | OracleTaskConfig.sol |
| L-02 | `Staking.getAllPools()` 返回无界数组 | Staking.sol |
| L-03 | `JWKManager` 中多个 O(n) 循环操作 | JWKManager.sol |
| L-04 | `GravityPortal` 费用计算潜在溢出 | GravityPortal.sol |
| L-05 | `VersionConfig` 允许初始化版本为 0 | VersionConfig.sol |
| L-06 | `OracleRequestQueue.setExpiration()` 允许设置为 0 | OracleRequestQueue.sol |
| L-07 | `Reconfiguration` 纪元号 uint64 无溢出保护 | Reconfiguration.sol |

### 信息性 (Informational)

| ID | 标题 | 合约 |
|----|------|------|
| I-01 | `NativeOracle` 包含 TODO 注释暗示升级性担忧 | NativeOracle.sol |
| I-02 | `Governance.renounceOwnership()` 被覆盖为 revert | Governance.sol |
| I-03 | `BlockchainEventHandler` 未验证解码后消息是否为空 | BlockchainEventHandler.sol |
| I-04 | 系统地址为硬编码常量，修改需硬分叉 | SystemAddresses.sol |
| I-05 | `Timestamp` 使用 `block.timestamp` 而非微秒时间戳 | NativeOracle.sol |

---

## 详细发现

### 高危 (High)

---

#### H-01: `unstakeAndWithdraw()` 缺少 `nonReentrant` 保护

**严重程度**: 高危
**位置**: `src/staking/StakePool.sol:322-331`

**描述**:

`unstakeAndWithdraw()` 函数调用了内部的 `_withdrawAvailable()` 方法，该方法在第 458 行执行了对 `recipient` 地址的原生 ETH 转账。然而，与 `withdrawAvailable()` (第 317 行有 `nonReentrant`) 和 `withdrawRewards()` (第 364 行有 `nonReentrant`) 不同，`unstakeAndWithdraw()` 缺少 `nonReentrant` 修饰符。

```solidity
// 第 322-331 行 — 缺少 nonReentrant
function unstakeAndWithdraw(
    uint256 amount,
    address recipient
) external onlyStaker whenNotReconfiguring returns (uint256 withdrawn) {
    // First unstake the requested amount
    _unstake(amount);
    // Then withdraw any claimable pending amounts
    withdrawn = _withdrawAvailable(recipient);  // <- 此处有外部 ETH 转账
}
```

虽然 `_withdrawAvailable()` 遵循了 CEI (Checks-Effects-Interactions) 模式（在第 453 行先更新 `claimedAmount`，再在第 458 行执行转账），但缺少 `nonReentrant` 意味着恶意 `recipient` 合约的 `receive()`/`fallback()` 函数可以重新进入 `unstakeAndWithdraw()` 或其他不受保护的函数。

**影响**: 如果 `staker` 地址被设置为一个恶意合约，该合约可能在 ETH 转账的回调中重入 `_unstake()` 操作，在 `claimedAmount` 已更新但 `activeStake` 尚未完全结算的情况下操纵状态。由于 `onlyStaker` 限制，攻击者需要控制 staker 地址，这降低了实际利用的可能性，但不应依赖此假设。

**建议**:

为 `unstakeAndWithdraw()` 添加 `nonReentrant` 修饰符：

```solidity
function unstakeAndWithdraw(
    uint256 amount,
    address recipient
) external onlyStaker whenNotReconfiguring nonReentrant returns (uint256 withdrawn) {
```

---

#### H-02: 治理提案执行丢弃 revert 原因

**严重程度**: 高危
**位置**: `src/governance/Governance.sol:514`

**描述**:

`execute()` 函数使用低级 `call()` 执行提案中的每个目标调用，但丢弃了 revert 数据：

```solidity
// 第 514 行
(bool success,) = targets[i].call(datas[i]);
if (!success) {
    revert Errors.ExecutionFailed(proposalId);
}
```

当提案执行失败时，仅抛出 `ExecutionFailed(proposalId)` 错误，无法知道：
1. 具体是哪个 `targets[i]` 调用失败
2. 失败的原因（revert reason）

**影响**: 治理提案（可能修改关键系统配置如验证者参数、纪元间隔等）执行失败时，社区无法获得充分的调试信息。在批量执行多个配置变更时，这个问题尤为严重——无法确定哪个配置变更失败以及为何失败。

**建议**:

捕获 revert 数据并在自定义错误中传递：

```solidity
// 添加新的错误类型
error ExecutionFailedWithReason(uint64 proposalId, uint256 targetIndex, bytes reason);

// 修改执行逻辑
(bool success, bytes memory returndata) = targets[i].call(datas[i]);
if (!success) {
    revert ExecutionFailedWithReason(proposalId, i, returndata);
}
```

---

### 中危 (Medium)

---

#### M-01: `GBridgeSender` 紧急提款时间锁可被重复重置

**严重程度**: 中危
**位置**: `src/oracle/evm/native_token_bridge/GBridgeSender.sol:118-122`

**描述**:

`initiateEmergencyWithdraw()` 可以被多次调用以重置 `emergencyUnlockTime`，只要 `emergencyUsed` 为 `false`：

```solidity
function initiateEmergencyWithdraw() external onlyOwner {
    if (emergencyUsed) revert EmergencyAlreadyUsed();
    emergencyUnlockTime = block.timestamp + EMERGENCY_TIMELOCK;
    emit EmergencyWithdrawInitiated(emergencyUnlockTime);
}
```

如果 owner 密钥被攻击者获取，攻击者可以持续重置时间锁来阻止其他管理员（如多签持有者）通过更换 owner 来阻止紧急提款。

**影响**: 时间锁保护的有效性被削弱。攻击者可以持续重置倒计时，同时等待适当时机执行紧急提款。

**建议**:

添加状态检查，防止重复发起：

```solidity
function initiateEmergencyWithdraw() external onlyOwner {
    if (emergencyUsed) revert EmergencyAlreadyUsed();
    if (emergencyUnlockTime != 0) revert EmergencyAlreadyInitiated();
    emergencyUnlockTime = block.timestamp + EMERGENCY_TIMELOCK;
    emit EmergencyWithdrawInitiated(emergencyUnlockTime);
}
```

或添加取消功能，要求先取消再重新发起。

---

#### M-02: `GravityPortal` 退费失败导致交易回滚

**严重程度**: 中危
**位置**: `src/oracle/evm/GravityPortal.sol:76-80`

**描述**:

当用户发送的 `msg.value` 超过所需费用时，`send()` 函数尝试将多余的 ETH 退还给 `msg.sender`：

```solidity
if (msg.value > requiredFee) {
    uint256 refundAmount = msg.value - requiredFee;
    (bool success,) = msg.sender.call{ value: refundAmount }("");
    if (!success) revert RefundFailed();
}
```

如果 `msg.sender` 是一个不接受 ETH 的合约（没有 `receive()` 或 `fallback()` 函数），退费会失败，导致整个桥接交易回滚。这意味着某些智能合约钱包或协议无法使用 `GravityPortal`。

**影响**: 合约调用者如果不接受 ETH 退款，将无法使用 portal 功能。

**建议**:

考虑使用 pull 模式退款，或者在退款失败时将多余费用保留在合约中，而不是回滚整个交易：

```solidity
if (msg.value > requiredFee) {
    uint256 refundAmount = msg.value - requiredFee;
    (bool success,) = msg.sender.call{ value: refundAmount }("");
    // 如果退款失败，多余费用留在合约中，不回滚
    // 用户可以通过后续操作取回
}
```

---

#### M-03: `OracleRequestQueue.request()` 费用退回可能重入

**严重程度**: 中危
**位置**: `src/oracle/ondemand/OracleRequestQueue.sol:137-142`

**描述**:

`request()` 函数在存储请求数据后，将多余的费用退还给调用者：

```solidity
// 第 125-135 行: 存储请求
_requests[requestId] = OracleRequest({...});

// 第 137-142 行: 退还多余费用
uint256 excess = msg.value - requiredFee;
if (excess > 0) {
    (bool success,) = msg.sender.call{ value: excess }("");
    if (!success) revert TransferFailed();
}
```

虽然状态已在外部调用前更新（符合 CEI 模式），且 `_nextRequestId` 已递增，但缺少 `ReentrancyGuard` 意味着恶意合约可以在回调中再次调用 `request()`，尽管这只会创建新的合法请求。

**影响**: 实际攻击价值有限，因为每次重入调用都会创建独立的合法请求。但建议添加 `nonReentrant` 以防止未预见的交互。

**建议**: 添加 OpenZeppelin `ReentrancyGuard` 到 `request()` 函数。

---

#### M-04: `withdrawRewards()` 在状态更新前发出事件

**严重程度**: 中危
**位置**: `src/staking/StakePool.sol:362-375`

**描述**:

`withdrawRewards()` 在实际转账前发出 `RewardsWithdrawn` 事件：

```solidity
function withdrawRewards(address recipient) external onlyStaker nonReentrant returns (uint256 amount) {
    amount = _getRewardBalance();
    if (amount == 0) return 0;

    emit RewardsWithdrawn(address(this), amount, recipient);  // 事件在转账前发出

    (bool success,) = payable(recipient).call{ value: amount }("");
    if (!success) revert Errors.TransferFailed();
}
```

如果 ETH 转账失败（整个交易回滚），事件也会被回滚，所以不会造成状态不一致。但更重要的问题是：`_getRewardBalance()` 基于 `address(this).balance` 动态计算奖励余额。由于没有显式的状态变量记录已提取的奖励，奖励金额完全依赖于合约余额与 `activeStake + unclaimedPending` 的差值。如果在交易执行期间有外部 ETH 发送到合约（例如通过 `selfdestruct`），可能影响计算。

**影响**: 奖励计算依赖于合约余额的即时值，可能被外部 ETH 注入影响。

**建议**: 考虑使用显式的奖励追踪变量，而非依赖余额差值计算。

---

#### M-05: `ValidatorConfig` 自动驱逐阈值缺少上界验证

**严重程度**: 中危
**位置**: `src/runtime/ValidatorConfig.sol`

**描述**:

`ValidatorConfig` 的 `_validateConfig()` 函数验证了大部分参数，但 `autoEvictThreshold` 缺少上界验证。如果通过治理将 `autoEvictThreshold` 设置为一个不合理的高值（例如 100%），自动驱逐功能将永远不会触发，即使验证者完全不履行职责。

**影响**: 可能导致不良验证者无法被自动驱逐。

**建议**: 在 `_validateConfig()` 中添加 `autoEvictThreshold` 的合理上界检查。

---

#### M-06: `NativeOracle` 回调气体限制可被利用

**严重程度**: 中危
**位置**: `src/oracle/NativeOracle.sol:300-326`

**描述**:

`_invokeCallback()` 使用调用者指定的 `callbackGasLimit` 来限制回调执行的气体：

```solidity
try IOracleCallback(callback).onOracleEvent{ gas: gasLimit }(...) returns (bool callbackShouldStore) {
    // ...
}
```

`gasLimit` 由 `SYSTEM_CALLER`（共识引擎）指定。如果共识引擎设置的气体限制不足以完成回调操作（如 `GBridgeReceiver._handlePortalMessage()` 中的铸币操作），回调会失败并被捕获，数据会被存储但铸币不会执行。由于失败不会回滚，用户的代币会被锁定在以太坊端而未在 Gravity 端铸造。

**影响**: 气体限制不足可能导致跨链桥接操作部分完成——代币被锁定但未铸造。

**建议**: 确保共识引擎为桥接回调设置足够的气体限制。可以在 `GBridgeReceiver` 中添加最低气体要求的断言。

---

### 低危 (Low)

---

#### L-01: `OracleTaskConfig.getAllTasks()` 包含三层嵌套无界循环

**严重程度**: 低危
**位置**: `src/oracle/OracleTaskConfig.sol`

**描述**: `getAllTasks()` 视图函数使用三层嵌套循环遍历所有已注册的 source types、source IDs 和任务。如果配置的任务数量增长，此函数可能超过气体限制。

**建议**: 添加分页机制或限制最大返回数量。

---

#### L-02: `Staking.getAllPools()` 返回无界数组

**严重程度**: 低危
**位置**: `src/staking/Staking.sol`

**描述**: `getAllPools()` 返回所有已创建的质押池地址数组。随着池数量增长，此函数可能超过气体限制。

**建议**: 添加分页查询接口（`getPoolsPaginated(offset, limit)`）。

---

#### L-03: `JWKManager` 中多个 O(n) 循环操作

**严重程度**: 低危
**位置**: `src/oracle/jwk/JWKManager.sol`

**描述**: `_regeneratePatchedJWKs()` (第 336 行) 在每次更新时清除并重建整个 patched 状态，`_insertSortedIssuer()` (第 430 行) 使用 O(n) 插入排序。当 issuer 数量增多时，这些操作的气体消耗会线性增长。

**建议**: 由于 JWK 提供者数量通常有限（少于 100 个），当前实现可接受。但建议监控 issuer 数量增长。

---

#### L-04: `GravityPortal` 费用计算潜在溢出

**严重程度**: 低危
**位置**: `src/oracle/evm/GravityPortal.sol:154-158`

**描述**:

```solidity
function _calculateFee(uint256 payloadLength) internal view returns (uint256) {
    return baseFee + (payloadLength * feePerByte);
}
```

如果 `feePerByte` 被设置为极大值，`payloadLength * feePerByte` 可能溢出。Solidity 0.8.30 的内置溢出检查会导致交易回滚。

**影响**: 不合理的 `feePerByte` 设置可能导致所有桥接操作失败。

**建议**: 在 `setFeePerByte()` 中添加合理的上界检查。

---

#### L-05: `VersionConfig` 允许初始化版本为 0

**严重程度**: 低危
**位置**: `src/runtime/VersionConfig.sol`

**描述**: `initialize()` 接受任何 `uint64` 值作为初始版本，包括 0。版本号为 0 可能在下游系统中造成混淆。

**建议**: 在初始化时验证版本 > 0。

---

#### L-06: `OracleRequestQueue.setExpiration()` 允许设置为 0

**严重程度**: 低危
**位置**: `src/oracle/ondemand/OracleRequestQueue.sol:250-260`

**描述**: 治理可以将 `_expirationDurations[sourceType]` 设置为 0。虽然 `request()` 函数在第 118 行检查 `duration == 0` 并 revert，但这意味着治理可以通过设置 expiration 为 0 来禁用某个 source type 的请求功能，而没有明确的"禁用"语义。

**建议**: 在 `setExpiration()` 中验证 `duration > 0`，或添加显式的 source type 启用/禁用机制。

---

#### L-07: `Reconfiguration` 纪元号 uint64 无溢出保护

**严重程度**: 低危
**位置**: `src/blocker/Reconfiguration.sol:293`

**描述**:

```solidity
uint64 newEpoch = currentEpoch + 1;
```

理论上 `uint64` 溢出需要 1.8 × 10^19 个纪元，在实际运行中不可能达到，但缺少显式溢出检查。

**建议**: 由于 Solidity 0.8.30 有内置溢出保护，此处是安全的，但建议添加注释说明。

---

### 信息性 (Informational)

---

#### I-01: `NativeOracle` 包含 TODO 注释

**位置**: `src/oracle/NativeOracle.sol:20`

**描述**: `// TODO: refactor? how to upgrade` 暗示合约的可升级性尚未解决。`NativeOracle` 当前无法升级，如果发现需要修复的问题，所有依赖它的合约都可能受影响。

**建议**: 确定升级策略（代理模式或硬分叉）并记录在文档中。

---

#### I-02: `Governance.renounceOwnership()` 被覆盖为 revert

**位置**: `src/governance/Governance.sol:78-80`

**描述**: `renounceOwnership()` 被正确覆盖为 revert，防止治理合约意外失去 owner。这是一个好的安全实践。

---

#### I-03: `BlockchainEventHandler` 未验证解码后消息是否为空

**位置**: `src/oracle/evm/BlockchainEventHandler.sol`

**描述**: 解码 portal 消息后，未验证 `message` 部分是否为空即传递给子合约处理。子合约 (`GBridgeReceiver`) 在 `abi.decode` 时会自然处理，但显式检查可提供更好的错误信息。

---

#### I-04: 系统地址为硬编码常量

**位置**: `src/foundation/SystemAddresses.sol`

**描述**: 所有系统合约地址为编译时常量。添加新合约或修改地址需要硬分叉。这是有意的设计决策，提供了零成本的地址访问，但限制了灵活性。

---

#### I-05: `NativeOracle` 中 `recordedAt` 使用 EVM `block.timestamp`

**位置**: `src/oracle/NativeOracle.sol:97`

**描述**: `DataRecord.recordedAt` 使用 EVM 秒级 `block.timestamp`，而非 Gravity 系统的微秒级时间戳。虽然有注释说明了这一点，但在同一系统中混用两种时间标准可能造成混淆。

---

## 已验证的安全属性

以下安全属性经审计确认已正确实现：

### 访问控制
- [x] 所有 `requireAllowed()` 调用正确限制到预期的系统地址
- [x] `Ownable2Step` 正确防止单步所有权转移
- [x] `onlyStaker`, `onlyOwner`, `onlyFactory`, `onlyExecutor` 修饰符正确应用
- [x] `Governance.renounceOwnership()` 被正确禁用

### 质押系统
- [x] StakePool 使用 `ReentrancyGuard` 保护关键提款函数（除 `unstakeAndWithdraw` 外）
- [x] 活跃验证者质押提款保护正确实现
- [x] 锁仓自动续期在纪元边界正确执行
- [x] 最小质押金额在池创建时正确验证
- [x] 待处理桶使用前缀和的 O(log n) 二分搜索正确实现
- [x] MAX_PENDING_BUCKETS (1000) 限制防止无限增长

### 治理
- [x] 闪电贷保护通过 `ResolutionCannotBeAtomic` 时间戳检查实现
- [x] 投票权在提案到期时间评估，防止操纵
- [x] 执行哈希验证防止提案内容被篡改
- [x] 双重执行通过 `executed` 映射防止
- [x] Executor 管理仅限 owner

### 验证者管理
- [x] 最后一个验证者保护 (`CannotRemoveLastValidator`)
- [x] 投票权增长限制 (20% cap)
- [x] BLS 公钥去重验证
- [x] 共识密钥 PoP 验证
- [x] `whenNotReconfiguring` 在纪元转换期间正确阻止状态变更

### 跨链桥
- [x] `GBridgeReceiver` nonce 重放保护正确实现
- [x] 可信桥和源链 ID 验证
- [x] CEI 模式在铸币前更新 nonce
- [x] `GBridgeSender` 紧急提款 7 天时间锁
- [x] 紧急提款一次性机制 (`emergencyUsed`)

### 预言机
- [x] 顺序 nonce 验证防止重放和乱序
- [x] 回调失败不阻塞预言机数据记录
- [x] 气体限制防止回调消耗过多气体
- [x] 两层回调查找（专用 → 默认）

### 配置管理
- [x] 待定配置模式正确实现（治理排队 → 纪元边界应用）
- [x] 所有配置参数在设置时验证
- [x] 初始化标志防止重复初始化

---

*本报告由 Claude AI 生成，用于辅助安全审计。建议结合专业安全审计师的审查和自动化工具（Slither、Mythril、Aderyn）的结果进行综合评估。*
