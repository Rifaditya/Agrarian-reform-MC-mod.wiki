# 💻 Brigadier 命令与服务器管理

**Agrarian Reform** 与 Minecraft 的 Brigadier 命令引擎及原生 `/gamerule` 系统无缝集成。

---

## 📊 命令特性信息框

| Property | Value |
| :--- | :--- |
| **命令引擎** | Mojang Brigadier (`net.minecraft.commands`) |
| **Primary Admin Entry**| `/gamerule agrarian_reform:<rule>` |
| **权限等级** | 2 级（修改设置需 OP / 管理员权限） |
| **Tab 补全** | 所有命名空间规则均支持动态 Tab 补全 |

---

## 🛠️ 使用与管理配置示例

### 1. 土壤与防护控制
```bash
# 开启完全防踩踏保护，享受轻松游戏
/gamerule agrarian_reform:total_trample_immunity true

# 重新启用拟真踩踏机制（需软步装备）
/gamerule agrarian_reform:total_trample_immunity false
```

### 2. 灌溉与天气微调
```bash
# 将水源方块灌溉半径扩展至 10 格
/gamerule agrarian_reform:hydration_source_range 10

# 将雨露生长加速提升为每随机刻额外增长 2 阶段
/gamerule agrarian_reform:rain_growth_acceleration 2
```

### 3. 全局生长速度校准
```bash
# 将所有作物生长速度加速至双倍 (200%)
/gamerule agrarian_reform:global_growth_multiplier 200

# 暂停全球所有作物生长 (0%)
/gamerule agrarian_reform:global_growth_multiplier 0
```

---

*See also: [[游戏规则 (GameRules) 参考|zh_cn-GameRules]] and [[双层配置系统|zh_cn-Configuration]]*.
