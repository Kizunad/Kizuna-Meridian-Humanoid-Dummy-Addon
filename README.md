# Kizuna 经脉训练假人

Minecraft 26.2 Fabric 附属：玩家尺寸的灰色训练假人，身体由 Vanilla-Humanoid-Threatening 按 Human 成人模板真实生成，
伤害全部经 Vanilla-Damage 与 Framework 结算。假人不会死亡，部位可以停在 0 HP；攻击者右上角显示每次命中的部位、剂量与受伤组织。

使用方法、命令、击打报告协议与验证记录统一维护在 [Wiki](docs/wiki/Home.md)。

原创部分采用 [PolyForm Noncommercial 1.0.0](LICENSE)，第三方依赖见 [许可说明](THIRD_PARTY_NOTICES.md)。

## 构建与测试

不需要维护者用的 kz 脚本。装好 JDK 25，把 [Kizuna-Meridian-Mod-Framework](https://github.com/Kizunad/Kizuna-Meridian-Mod-Framework) 和本仓克隆到同一个目录，在本仓目录运行：

```sh
python3 ../Kizuna-Meridian-Mod-Framework/scripts/siblings.py
./gradlew test
```

`siblings.py` 克隆缺的兄弟仓，并编好编译时要读的别的仓 JAR。GameTest、客户端验收和提 PR 的约定见[参与开发](https://github.com/Kizunad/Kizuna-Meridian-Mod-Framework/blob/main/CONTRIBUTING.md)。
