# Grid Map Generator

一个用于生成二维独立地图单元的轻量 Java Swing 组件。

[English](README.md)

## 项目概述

Grid Map Generator 展示游戏或仿真系统如何使用可复用的 `MapGrid` 对象构建地图。当前启动器生成固定的 20×30 网格，每个单元大小为 20×20 像素，并可供后续状态管理或交互扩展。

## 演示

![运行中的 Swing 应用生成了 20 行 30 列网格](assets/screenshots/grid-map-generated.png)

截图直接展示实际生成结果。由于当前界面只有一次生成操作，静态图比视频更能简洁表达价值。

## 功能

- 二维 `MapGrid` 对象数组
- 可独立访问的 Swing 单元格
- 可复用的网格生成方法
- 简单桌面启动器

## 运行

仓库中的 JAR 已在 Java 25 上验证：

```bash
java -jar Grid-Map-Generator.jar
```

## 当前范围

启动器目前固定使用 20 行、30 列和 20×20 单元尺寸。自定义能力存在于代码接口中，当前 UI 并未提供运行时参数控件。
