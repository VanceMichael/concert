# GrabTicketService 抢票流程分析

## 1. 完整调用链路分析

### 1.1 从用户发起请求到订单创建成功的完整流程：

```
用户发起抢票请求
    ↓
GrabTicketController.grabTicket()
    ↓
GrabTicketService.grabTicket()
    ├─ 0. 检查用户状态（checkUserStatus）
    │   └─ UserMapper.selectById()
    ├─ 1. 令牌桶限流检查（checkTokenBucketRateLimit）
    │   ├─ 用户维度限流
    │   └─ IP维度限流
    ├─ 2. 校验票档和演唱会状态
    │   ├─ TicketTierMapper.selectById()
    │   └─ ConcertMapper.selectById()
    ├─ 3. Redis 库存初始化检查
    │   └─ redisTemplate.hasKey()
    │   └─ redisTemplate.opsForValue().set()
    ├─ 4. Redis 原子扣减库存
    │   └─ redisTemplate.execute(DEDUCT_STOCK_LUA)
    ├─ 5. 创建订单
    │   └─ OrderMapper.insert()
    ├─ 6. 异步校验 MySQL 库存（asyncVerifyMySQLStock）
    │   └─ TicketTierMapper.deductStock()
    │   └─ 成功：记录日志
    │   └─ 失败：回滚 Redis 库存 + 取消订单
    ├─ 7. 发送延迟消息（15分钟后检查支付状态）
    │   └─ RabbitTemplate.convertAndSend()
    └─ 8. 发送通知
        └─ NotificationService.sendPersonalNotification()
```

## 2. Redis Lua 脚本 DEDUCT_STOCK_LUA 原子性保证

### 2.1 Lua 脚本内容：

```lua
local stock = tonumber(redis.call('get', KEYS[1]))
if stock == nil then return -1 end
if stock < tonumber(ARGV[1]) then return 0 end
redis.call('decrby', KEYS[1], ARGV[1])
return 1
```

### 2.2 原子性保证机制：

1. **Redis 单线程执行模型**：Redis 使用单线程处理所有命令，Lua 脚本在执行过程中不会被其他命令打断。

2. **脚本原子性**：整个 Lua 脚本作为一个整体执行，要么全部执行，要么全部不执行。

3. **服务器端执行**：Lua 脚本在 Redis 服务器端执行，减少了网络往返开销。

4. **返回值含义**：
   - `-1`：库存键不存在
   - `0`：库存不足
   - `1`：扣减成功

## 3. 先扣减 Redis 库存再异步校验 MySQL 库存的设计优缺点

### 3.1 设计思路：
- **Redis 作为缓存层，提供快速响应
- **MySQL** 作为持久化层，保证数据一致性
- **异步校验**：在 Redis 扣减成功后，异步校验 MySQL 库存

### 3.2 优点：

1. **高性能**：Redis 操作速度快，能支撑高并发抢票场景
2. **高可用性**：减少数据库直接压力，避免数据库成为瓶颈
3. **用户体验好**：快速响应用户请求，减少等待时间
4. **容错性强**：通过异步校验保证最终一致性

### 3.3 缺点：

1. **数据一致性风险**：在高并发场景下，可能出现超卖（但通过异步回滚机制解决
2. **复杂性增加**：需要处理回滚逻辑，增加系统复杂度
3. **用户体验波动**：可能出现抢票成功后又被取消的情况
4. **最终一致性**：不是强一致性，存在短暂的数据不一致窗口

## 4. Mermaid 流程图

```mermaid
flowchart TD
    A[用户发起抢票请求] --> B[检查用户状态]
    B --> C{用户状态正常?}
    C -->|是| D[令牌桶限流检查]
    C -->|否| Z[返回错误]
    D --> E{限流通过?}
    E -->|是| F[校验票档和演唱会状态]
    E -->|否| Z
    F --> G{状态正常?}
    G -->|是| H[Redis 库存初始化检查]
    G -->|否| Z
    H --> I{Redis 库存存在?}
    I -->|否| J[从 MySQL 同步库存到 Redis]
    I -->|是| K[Redis 原子扣减库存]
    J --> K
    K --> L{扣减成功?}
    L -->|是| M[创建订单]
    L -->|否| Z
    M --> N[异步校验 MySQL 库存]
    N --> O{MySQL 库存充足?}
    O -->|是| P[发送延迟消息]
    O -->|否| Q[回滚 Redis 库存 + 取消订单]
    P --> R[发送通知]
    Q --> R
    R --> S[返回订单信息]
```

## 5. 关键技术点总结

1. **双层库存管理**：Redis + MySQL 双层库存管理
2. **原子性保证**：Lua 脚本保证 Redis 操作原子性
3. **限流机制**：令牌桶算法实现用户和 IP 维度限流
4. **异步处理**：异步校验 MySQL 库存，提高并发处理
5. **消息队列**：RabbitMQ 延迟消息实现订单超时检查
6. **最终一致性**：通过回滚机制保证数据最终一致性
