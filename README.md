<div align="center">

# 🐸 青蛙天气 · Froggy Weather Widget

**把谷歌天气里那只小青蛙，请到 iPhone 桌面上。**

天气一变，青蛙就换一身行头、换一个地方待着。

![平台](https://img.shields.io/badge/平台-iPhone%20·%20Scriptable-2ea44f)
![插画](https://img.shields.io/badge/青蛙插画-231%20张-ff8c42)
![天气](https://img.shields.io/badge/天气-18%20种-4c9be8)
![许可](https://img.shields.io/badge/代码许可-MIT-lightgrey)

作者：[@wutongshu123456](https://github.com/wutongshu123456)

<img src="img/preview.jpg" width="520" alt="小组件样子">

</div>

---

## 这是什么

一个 iPhone 桌面天气小组件脚本，跑在免费的 [Scriptable](https://apps.apple.com/app/scriptable/id1405459188) 里。

它用的是 2026 年谷歌重画的新版 Froggy：厚涂质感、带纵深的那一套，一共 **231 张、18 种天气**。晴天它浇花，夜里它看星星，下雨它穿雨衣赶车，暴雨暴雪它就躲进蘑菇屋里看书。

## 有什么不一样

- **图是全的。** 231 张新版插画全部接入，每一种天气、白天黑夜、冷暖都有对应的青蛙，不是十几张图来回轮。
- **挑图挑得细。** 按 天气 × 白天黑夜 × 温度 三样一起挑：10 度以下换穿厚衣服那组，0 度以下换冰冻那组，暴雨、暴雪、重度霾、酷暑严寒用躲进蘑菇屋那组。同一组里有多张就随机换，天天不重样。
- **昼夜自己算。** 白天黑夜按经纬度算日出日落，不靠天气源，傍晚不会还挂着太阳。
- **国内能用。** 天气走彩云天气，国内直连；精确到你填的经纬度。
- **图存在手机里。** 第一次运行把图一次下完（小号方图，约 10M），之后小组件不再联网取图，刷新快、省流量、断网也有青蛙。
- **钥匙不进文件。** 彩云钥匙只存在手机钥匙串里，脚本文件发给别人也看不到。
- **断网不白屏。** 取不到新天气时显示上一次的数据，并标出是几点的。
- **构图专门调过。** 上面留一片天放字，下面是整幅场景，字不压青蛙。小号、中号、大号都支持。

<div align="center"><img src="img/scenes.jpg" width="640" alt="几种天气的图"></div>

## 怎么用

**准备两样东西**

1. iPhone 上装 [Scriptable](https://apps.apple.com/app/scriptable/id1405459188)（免费）。
2. 一个彩云天气的钥匙（token）：到[彩云天气开放平台](https://platform.caiyunapp.com/)注册后申请，个人用有免费额度。

**安装（约 3 分钟）**

1. 下载本仓库的 [`青蛙天气.js`](青蛙天气.js)，用“文件”App 放进 iCloud 云盘的 `Scriptable` 文件夹；或者在 Scriptable 里点右上角 `+` 新建脚本，把内容整段粘进去。
2. 在 Scriptable 里点一下这个脚本运行。第一次会弹框，把彩云钥匙粘进去。
3. 接着它会下载青蛙图，一共 231 张。图放在 GitHub 上，下不动时请挂代理再点一次，只会补没下到的。
4. 下完后在菜单里点“预览小组件”看效果。
5. 回到桌面，长按空白处 → 左上角 `+` → 找到 Scriptable → 选小号或中号 → 添加。再长按这个小组件 → 编辑小组件 → Script 选“青蛙天气”。

**换成你的城市**

打开脚本，改最上面三行就行：

```js
const CITY = "盐城";   // 显示的城市名
const LAT = 33.39;     // 纬度
const LON = 120.16;    // 经度
```

**菜单里有什么**

在 Scriptable 里运行脚本会出菜单：预览小组件、重新下载青蛙图、换彩云钥匙。

## 两个版本

| 版本 | 文件 | 青蛙图 | 说明 |
| --- | --- | --- | --- |
| **新版（推荐）** | [`青蛙天气.js`](青蛙天气.js) | 2026 新版 231 张 | 按天气、昼夜、冷暖挑图 |
| 经典版 | [`经典版/青蛙天气_经典版.js`](经典版/青蛙天气_经典版.js) | 老版扁平画 51 张 | 喜欢老画风的用这个，用法一样 |

<details>
<summary>看看经典版的图</summary>
<div align="center"><img src="img/classic.jpg" width="560" alt="经典版 51 张"></div>
</details>

两个版本的图各存各的，互不影响，可以都装上。

## 常见问题

- **显示“天气没取到”**：钥匙没填对或者没网。在 Scriptable 里运行脚本，菜单里点“换彩云钥匙”重填。
- **显示“青蛙图没下到，要挂节点”**：图还没下到手机。挂上代理，在 Scriptable 里运行一次脚本。
- **天气文字后面带个时间**：这次没取到新数据，显示的是那个时间取到的。
- **多久刷新一次**：脚本请求每 30 分钟刷新，实际由 iOS 安排，可能晚一些。

## 图从哪来

- 新版图存放在作者的图库仓库 [froggy-weather](https://github.com/wutongshu123456/froggy-weather)，里面还有完整原图。
- 经典版图来自 [submarines-and/froggy-skies](https://github.com/submarines-and/froggy-skies)。

## 版权说明

- 本仓库的**脚本代码**由 [@wutongshu123456](https://github.com/wutongshu123456) 编写，以 [MIT 许可](LICENSE)开放，欢迎自用和修改，转载请保留作者署名。
- 青蛙 **Froggy 的插画版权归 Google 所有**。本项目与 Google 无关，仅供个人学习和自用，请勿商用。
- 天气数据由彩云天气提供。

---

<div align="center">
觉得好玩的话，点个 ⭐ 再走。
</div>
