# FairyGUI 项目创建检查清单

## 创建前检查

- [ ] 确定项目设计分辨率（如 750×1334 竖屏）
- [ ] 规划包结构（CommonPkg / MainPkg / GamePkg / ResultPkg...）
- [ ] 每个包 ID 规划为 **8 字符**
- [ ] 规划资源 ID 前缀（ab/cd/ef/gh...）

## 创建项目检查

- [ ] 创建 `.fairy` 文件：`<project version="5.0" />`
- [ ] 创建 `assets/` 目录
- [ ] 创建 `.gitignore` 排除 `.objs/`

## 创建包检查

- [ ] 包目录名与 package.xml 中 name 一致
- [ ] 包 ID 为 **8 字符**
- [ ] 所有需要跨包引用的组件设置 `exported="true"`
- [ ] 资源 ID 为 5 字符，同包内不重复
- [ ] 组件文件名与 package.xml 中 name 完全一致（含 .xml）

## 创建组件检查

- [ ] XML 声明：`<?xml version="1.0" encoding="utf-8"?>`
- [ ] 根标签：`<component size="宽,高">`
- [ ] Button 组件：
  - [ ] `extention="Button"`
  - [ ] 控制器名 `button`，页面 `up,down,over,selectedOver`
  - [ ] 标题元素 `name="title"`
  - [ ] 图标元素 `name="icon"`
  - [ ] graph 和 text 都加了 `<relation target="" sidePair="width-width,height-height,center-center,middle-middle"/>`

## 跨包引用检查

- [ ] `pkg` 属性值为 8 字符包 ID
- [ ] `src` 属性值为目标包内资源 ID
- [ ] `ui://` URL 格式：`ui://` + 8字符包ID + 资源ID（无斜杠）
- [ ] 目标组件在目标包的 package.xml 中 `exported="true"`

## 颜色检查

- [ ] `fillColor` 使用 ARGB 格式（`#ffFF6B6B`）
- [ ] `color` 使用 ARGB 格式（`#ffffffff`）
- [ ] 透明度在前：`#1eFF6B6B`（12% 透明红）

## 编辑器验证

- [ ] 在 FairyGUI 编辑器中打开项目
- [ ] 双击每个包/组件能正常打开
- [ ] 跨包引用的组件正常显示
- [ ] Button 不同尺寸下背景和文字居中
- [ ] Controller 切换页面时 gearDisplay 正常
