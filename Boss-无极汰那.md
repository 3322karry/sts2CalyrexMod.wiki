# Boss：无极汰那（Eternatus）

荣耀幕（第三幕）Boss，随机加入 Boss 池（4 选 1，不替换原 Boss）。

- 中文名：无极汰那（Eternatus）`ETERNATUS_BOSS`
- 专属 BGM（阶段 1/2 无限循环）、专属战斗背景
- 地图 Boss 节点：专属图标（无极巨化紫色调）

---

## 战斗机制

- **阶段 1**（368/408 HP）：无极巨化形态，死亡后下回合复活
- **阶段 2**（768/828 HP）：无极巨化形态（精灵放大 3 倍），死亡后正常结束战斗
- 阶段 2 技能：混乱（破盾给虚弱/易伤/脆弱）、震慑（本回合只能打 1 张攻击）、多段攻击、回血
- 血量低于 170 时眩晕一回合
- 死亡复活后移除复活机制（不会出现"阶段 3"）

---

## 状态机（Mermaid）

### 阶段 1

```mermaid
stateDiagram-v2
    [*] --> 状态牌: 开场
    状态牌: STATUS1_MOVE<br/>塞2诅咒+2眩晕(AttackDebuffTrigger)
    重击: BIG_HIT_MOVE<br/>23伤(AttackHeavy)
    加力: BUFF_MOVE<br/>+2力(BuffTrigger)
    三段: MULTI_HIT_MOVE<br/>3伤×3(AttackMulti)
    防御: DEFEND_MOVE<br/>40格挡(BlockTrigger)
    状态牌 --> 重击
    重击 --> 加力
    加力 --> 三段
    三段 --> 防御
    防御 --> 重击
    重击 --> 眩晕: 血量<170
    眩晕 --> 重击: 下回合
    重击 --> 死亡: HP=0
    死亡 --> 复活: 下回合(DeadTrigger→RespawnTrigger)
    复活 --> 阶段2: 满血复活(SetMaxHp+Heal)
```

### 阶段 2

```mermaid
stateDiagram-v2
    [*] --> 攻击: 复活后
    攻击: P2_ATTACK_MOVE<br/>30伤+震慑(AttackHeavy)
    防御加力: P2_DEFEND_BUFF_MOVE<br/>30格挡+1力(AttackBlock)
    四段: P2_MULTI_MOVE<br/>4伤×4(AttackMulti)
    回血: P2_HEAL_MOVE<br/>回血+20格挡(HealTrigger)
    攻击 --> 防御加力
    防御加力 --> 四段
    四段 --> 回血
    回血 --> 攻击
    攻击 --> 死亡: HP=0
    死亡 --> [*]: 战斗胜利
```

### 复活流程详解

```mermaid
stateDiagram-v2
    [*] --> 死亡: 阶段1 HP=0
    死亡 --> 复活待机: TriggerDeadState<br/>SetMoveImmediate(RESPAWN_MOVE)
    复活待机 --> 复活: 下回合<br/>RespawnMove(RespawnTrigger)
    复活 --> 阶段2满血: SetMaxHp(768/828)<br/>+Heal+清负面效果
    阶段2满血 --> 移除复活: 移除EternatusRevivePower
    移除复活 --> 正常战斗: 阶段2循环
    正常战斗 --> 终局: HP=0(战斗胜利)
```

---

## 技能一览

| 技能 | 效果 | 动画键 |
|---|---|---|
| STATUS1_MOVE | 塞 2 诅咒 + 2 眩晕 | AttackDebuffTrigger |
| BIG_HIT_MOVE | 23 伤害 | AttackHeavy |
| BUFF_MOVE | +2 力量 | BuffTrigger |
| MULTI_HIT_MOVE | 3×3 伤害 | AttackMulti |
| DEFEND_MOVE | 40 格挡 | BlockTrigger |
| P2_ATTACK_MOVE | 30 伤害 + 震慑 | AttackHeavy |
| P2_DEFEND_BUFF_MOVE | 30 格挡 + 1 力 | AttackBlock |
| P2_MULTI_MOVE | 4×4 伤害 | AttackMulti |
| P2_HEAL_MOVE | 回血 + 20 格挡 | HealTrigger |

---

## 法律信息

## 创作许可

本模组的**原创创作内容**（角色设计文本、卡牌效果文本、事件文案、机制说明等）遵循 **CC BY-NC 4.0（知识共享-署名-非商业性使用 4.0 国际）** 许可：

- **BY（署名）**：转载、改编、再分发时须注明原作者（LampyStar_灯星兰）及原始出处
- **NC（非商业性使用）**：仅允许非商业用途，禁止用于商业目的或获取金钱收益
- 完整许可文本：https://creativecommons.org/licenses/by-nc/4.0/

### 第三方版权

- **《杀戮尖塔 2》**：MegaCrit 版权，本模组为玩家自制，与 MegaCrit 无关
- **宝可梦（Pokémon）**：任天堂 / Game Freak / Creatures 版权。本模组使用的宝可梦名称、形象、精灵图及音乐均为粉丝致敬用途，版权归原作者所有
- **音乐**：本模组使用的 BGM 为宝可梦游戏官方配乐（粉丝用途）

### 免责声明

本模组为免费的非商业粉丝作品。若您对内容有异议，请联系作者移除相关素材。
