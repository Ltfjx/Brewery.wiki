权限组使用**粗体**高亮，下面的所有权限都包括在这个权限组里

`brewery.user` 是所有玩家的默认组。权限组包含的权限或整个权限组可以被撤销。根据不同权限插件，可以通过以下方式实现：

* 把权限设置为false： `brewery.createbarrel.big: false`
* 使用前缀“-” ：`-brewery.createbarrel.big`

| 权限 | 描述 | 信息 |
|-------------|-------------|-----|
| **brewery.user** | **正常酿酒所需的全部权限** | **默认组**
| brewery.cmd.unlabel | 移除药水信息 | _指令:_ `UnLabel` |
| brewery.createbarrel | 允许建造所有类型的桶 |
| brewery.createbarrel.small | 允许建造小桶 |
| brewery.createbarrel.big | 允许建造大桶 |
| brewery.openbarrel | 允许打开所有类型的桶 |
| brewery.openbarrel.small | 允许打开小桶 |
| brewery.openbarrel.big | 允许打开大桶 |
| brewery.openbarrel.mc | 允许打开原版桶 |
| brewery.cauldron.time | 用时钟右击炼药锅查看当前发酵时间 |
| brewery.cauldron.insert | 在炼药锅中加入原料 |
| brewery.cauldron.fill | 用玻璃瓶从炼药锅中取出饮品 |
|  |  |
|  |  |
|  |  |
| **brewery.mod** | **允许设置苏醒点，并在醉酒时也能登录游戏** | **_允许传送到苏醒点！_** |
| _Everything from brewery.user_ |
| brewery.cmd.wakeup | 设置，检查和移除苏醒点 | _指令:_ `Wakeup *`
| brewery.bypass.logindeny | 总是能登录游戏，即使处于醉酒状态 |
|  |  |
|  |  |
|  |  |
| **brewery.admin** | **给予所有指令的权限** | **OP默认权限组** |
| _Everything from brewery.user_ |  |
| _Everything from brewery.mod_ |  |
| brewery.cmd.seal | 使用指令打开密封桌 | _指令:_ `seal` |
| brewery.cmd.info | 查看自己的醉酒值 | _指令:_ `Info`
| brewery.cmd.infoOther | 查看别人的醉酒值 | _指令:_ `Info [Player]`
| brewery.cmd.player | 设置玩家参数 | _指令:_ `[Player] *`
| brewery.cmd.wakeup | 设置，检查或移除苏醒点 | _指令_: `Wakeup *`
| brewery.cmd.copy | 复制饮品 | _指令:_ `Copy`
| brewery.cmd.delete | 删除饮品信息 | _指令:_ `Delete`
| brewery.cmd.create | 用指令创建饮品 | _指令:_ `Create`
| brewery.cmd.drink | 模拟喝下饮品 | _指令:_ `Drink`
| brewery.cmd.drinkOther | 在其他玩家身上模拟喝下饮品 | _指令:_ `Drink`
| brewery.cmd.puke | 用指令模拟呕吐 | _指令:_ `Puke`
| brewery.cmd.pukeOther | 在其他玩家身上模拟呕吐 | _指令:_ `Puke`
| brewery.cmd.persist | 使饮品持久 | _指令:_ `Persist`
| brewery.cmd.static | 锁定饮品 | _指令:_ `Static`
| brewery.cmd.reload | 重载配置文件 | _指令:_ `Reload`
|  |  |
|  |  |
|  |  |
| **brewery.*** | **给予全部权限，绕过配置文件** | |
| _Everything from brewery.user_ |  |
| _Everything from brewery.mod_ |  |
| _Everything from brewery.admin_ |  |
| brewery.bypass.overdrink | 忽略配置文件，过度饮酒也不会被踢出
| brewery.bypass.teleport | 忽略配置文件，过度饮酒后进入游戏也不会被传送到位置地点