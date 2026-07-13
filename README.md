# CS2 Test Plugin

整合两个 CS2 CounterStrikeSharp 插件：

## 1. BotAI (v1.8.6)
改进 CS2 机器人 AI 行为。

源自：[ed0ard/CS2-BotAI](https://github.com/ed0ard/CS2-BotAI)

构建：
```
dotnet build BotAI.csproj -c Release
```

## 2. BotAimImprover (v2.1.3)
改进 CS2 机器人的瞄准部位选择逻辑。

源自：[ed0ard/CS2-Bullseye-Bot](https://github.com/ed0ard/CS2-Bullseye-Bot)

> 需要安装 [Ray-Trace](https://github.com/FUNPLAY-pro-CS2/Ray-Trace) 插件

构建：
```
dotnet build BotAimImprover.csproj -c Release
```

## Installation
将编译后的 dll 文件放入 `game/csgo/addons/counterstrikesharp/plugins/` 对应插件目录下。
