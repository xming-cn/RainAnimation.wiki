## 这是什么?

Rain Animation 是一款由 小明（QQ：1360197420） 独立开发的一款完全开源的插件。

这款插件可以用于制作低延迟且高客制化基于流程的异步物品动画，并灵活的在几乎地方进行演出。但注意：该插件的核心理念是实现异步动画，如果对动画的异步性没有需求，请谨慎使用该插件。

## 初窥门径

插件配置文件夹中的 `/animations` 目录下的每一个文件都会被当作一个动画在插件被加载时被解析，推荐动画文件的后缀为 `.yml`（但非强制），每个动画文件的内容都应该看起来是这样的：

```yaml
Interval: 4 # 默认脚本行间隔
type: HEAD
Progress:
- '....'
- '....'
End:
- '....'
```

`type` 为脚本类型, 下面是可用的脚本类型
- MAIN_HAND
- HEAD
- TEXT_DISPLAY

根节点 `Progress` 和 `End` 下均为若干行脚本行，每个脚本行的执行间隔默认会延迟节点 `Interval` 下设置的默认延迟的刻数。

`Progress` 下为脚本开始执行时执行的脚本行列表，在 `Progress` 中脚本执行结束后 `End` 下脚本会被执行，除此以外，当脚本任何原因提前结束时 `End` 脚本也会执行，也就是说 `End` 脚本总会被执行，推荐写入复位脚本。

脚本行与脚本的配置请参考 Wiki 的其他页。

用以参考的完整配置：
```yaml
Interval: 4
Progress:
- 'Material DIAMOND_HOE --CustomModelData 10101'
- 'CustomModelData 10102'
- 'CustomModelData 10103'
- 'CustomModelData 10104'
- 'CustomModelData 10105'
- 'CustomModelData 10106'
- 'CustomModelData 10107'
- 'CustomModelData 10108'
- 'CustomModelData 10109'
- 'CustomModelData 10110'
End:
- 'Material DIAMOND_HOE --CustomModelData 10100'
```