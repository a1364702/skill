---
name: fairygui-xml-project
description: |
  手写 XML 创建 FairyGUI 编辑器项目。当用户需要创建 FairyGUI 项目、编写 package.xml、
  编写组件 XML、创建按钮/列表/窗口等 FairyGUI 组件、排查编辑器无法打开组件的问题时触发。
  触发词：FairyGUI、FGUI、创建FairyGUI项目、编写组件XML、package.xml、
  编辑器打不开、包ID、跨包引用、ui://、Button组件、Relation关联、
  手写XML、FairyGUI XML、创建包、创建组件、FairyGUI按钮、FairyGUI列表
version: 1.0.0
author: AI
tags: [FairyGUI, XML, UI编辑器, 游戏开发]
---

# FairyGUI XML 项目创建 Skill

## 概述

本 Skill 指导如何通过**手写 XML 文件**创建完整的 FairyGUI 编辑器项目，使项目能在 FairyGUI 编辑器中正常打开和使用。

## 核心知识库

- **Obsidian 知识库路径**：`C:\Users\lzhang\Documents\FairyGUI-Obsidian-KB`
- 如需详细了解某个主题，读取知识库中对应的 Markdown 文件

## ⚠️ 必须遵守的铁律

### 1. 包 ID 必须 8 字符

FairyGUI 运行时 `UIPackage.getItemByURL` 用 `substring(5,13)` 硬编码取 8 字符作为包 ID。

**包 ID 不足 8 字符 → ui:// URL 解析错误 → 编辑器打不开 + 运行时找不到资源**

### 2. 颜色格式用 ARGB

```
#AARRGGBB（不是 #RRGGBB 或 rgba()）
```

- `#ffFF6B6B` — 不透明珊瑚红
- `#1eFF6B6B` — 12% 透明红
- `#ffffffff` — 不透明白色

### 3. 按钮子元素必须加 Relation

Button 的 graph 和 text 必须添加：
```xml
<relation target="" sidePair="width-width,height-height,center-center,middle-middle"/>
```

### 4. Button 控制器必须叫 "button"

```xml
<controller name="button" pages="0,up,1,down,2,over,3,selectedOver" selected="0"/>
```

### 5. 跨包引用组件必须 exported="true"

```xml
<component id="ab001" name="BtnPrimary.xml" path="/" exported="true"/>
```

## 项目创建流程

### Step 1：创建项目目录

```
MyProject/
├── MyProject.fairy
├── assets/
│   ├── CommonPkg/
│   ├── MainPkg/
│   └── ...
└── settings/
```

### Step 2：创建 .fairy 文件

```xml
<project version="5.0" />
```

### Step 3：创建包

每个包 = `assets/` 下的一个子目录 + `package.xml`。

**package.xml 模板：**

```xml
<?xml version="1.0" encoding="utf-8"?>
<packageDescription id="XXXXXXXX" name="包名">
  <resources>
    <component id="XX001" name="组件名.xml" path="/" exported="true"/>
  </resources>
  <publish name="包名">
    <atlas name="Default" index="0"/>
  </publish>
</packageDescription>
```

### Step 4：创建组件

**普通组件模板：**

```xml
<?xml version="1.0" encoding="utf-8"?>
<component size="750,1334">
  <displayList>
    <graph id="n1" name="bg" xy="0,0" size="750,1334" type="rect" lineSize="0" fillColor="#ffF5F0E8"/>
  </displayList>
</component>
```

**Button 组件模板：**

```xml
<?xml version="1.0" encoding="utf-8"?>
<component size="280,80" extention="Button">
  <controller name="button" pages="0,up,1,down,2,over,3,selectedOver" selected="0"/>
  <displayList>
    <graph id="n1" name="n1" xy="0,0" size="280,80" type="rect" lineSize="0" fillColor="#ffFF6B6B" corner="12">
      <relation target="" sidePair="width-width,height-height,center-center,middle-middle"/>
    </graph>
    <text id="n2" name="title" xy="0,0" size="280,80" fontSize="28" color="#ffffffff" align="center" vAlign="middle" autoSize="none" text="按钮">
      <relation target="" sidePair="width-width,height-height,center-center,middle-middle"/>
    </text>
  </displayList>
  <Button/>
</component>
```

### Step 5：引用组件

**跨包引用：**
```xml
<component id="n7" name="startBtn" src="ab001" fileName="BtnPrimary.xml" pkg="c0mm0n1x" xy="175,900" size="400,90">
  <Button title="▶ 开始游戏"/>
</component>
```

**defaultItem 引用：**
```xml
<list id="n17" name="pieceList" defaultItem="ui://gam3pkgxef001" layout="flow_hz" lineGap="10" colGap="10"/>
```

## UI 元素速查

### graph — 纯色图形

```xml
<graph id="n1" name="bg" xy="0,0" size="750,1334" type="rect" lineSize="0" fillColor="#ffF5F0E8" corner="12"/>
```
- type: `rect`(矩形) / `eclipse`(椭圆)
- corner: `12`(统一圆角) / `0,0,200,200`(四角不同: 左上,右上,右下,左下)

### text — 文本

```xml
<text id="n3" name="titleText" xy="75,160" size="600,70" fontSize="48" color="#ffFF6B6B" align="center" vAlign="middle" autoSize="none" bold="true" text="标题"/>
```
- Button 内标题: `name="title"`
- Button 内图标: `name="icon"`

### loader — 动态图片

```xml
<loader id="n6" name="featureImage" xy="85,320" size="580,380" align="center" vAlign="middle" fill="scale"/>
```
- fill: `none`/`scale`/`scaleMatchHeight`/`scaleMatchWidth`/`scaleFree`/`scaleNoBorder`

### list — 列表

```xml
<list id="n17" name="pieceList" xy="50,840" size="660,280" layout="flow_hz" lineGap="10" colGap="10" defaultItem="ui://gam3pkgxef001"/>
```
- layout: `hz`/`vt`/`flow_hz`/`flow_vt`

### controller — 控制器

```xml
<controller name="phaseCtrl" pages="0,准备,1,标签编辑,2,猜测,3,结算" selected="0"/>
```
- 子元素联动显隐: `<gearDisplay controller="phaseCtrl" pages="0"/>`

### relation — 关联

```xml
<relation target="" sidePair="width-width,height-height,center-center,middle-middle"/>
```

### transition — 动效

```xml
<transition name="lockAnim">
  <item time="0" type="Scale" target="n11" value="1,1"/>
  <item time="0.1" type="Scale" target="n11" value="1.02,1.02"/>
  <item time="0.5" type="Scale" target="n11" value="1,1"/>
</transition>
```
- type: XY/Size/Scale/Pivot/Alpha/Rotation/Color

## 踩坑经验

1. **包 ID 8 字符** — 少 1 个字符都不行，substring(5,13) 硬编码
2. **Relation 不能忘** — 按钮的 graph 和 text 都必须加 relation
3. **exported="true"** — 跨包引用的组件必须在 package.xml 中设置
4. **ui:// 无斜杠** — `ui://c0mm0n1xab001`，不是 `ui://c0mm0n1x/ab001`
5. **fillColor 是 ARGB** — 不是 RGB，Alpha 在最前面
6. **.objs 可删** — 编辑器缓存，运行时不读取
7. **XML 必须发布** — 运行时读 .bin，不读 XML，必须通过编辑器发布
