# 组件 XML 模板集合

## 1. 空组件

```xml
<?xml version="1.0" encoding="utf-8"?>
<component size="800,600"/>
```

## 2. 带背景的组件

```xml
<?xml version="1.0" encoding="utf-8"?>
<component size="750,1334">
  <displayList>
    <graph id="n1" name="bg" xy="0,0" size="750,1334" type="rect" lineSize="0" fillColor="#ffF5F0E8"/>
  </displayList>
</component>
```

## 3. Button 组件（矩形背景）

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

## 4. Button 组件（圆形背景）

```xml
<?xml version="1.0" encoding="utf-8"?>
<component size="80,80" extention="Button">
  <controller name="button" pages="0,up,1,down,2,over,3,selectedOver" selected="0"/>
  <displayList>
    <graph id="n1" name="n1" xy="0,0" size="80,80" type="eclipse" lineSize="0" fillColor="#ff4ECDC4">
      <relation target="" sidePair="width-width,height-height,center-center,middle-middle"/>
    </graph>
    <text id="n2" name="icon" xy="0,0" size="80,80" fontSize="36" color="#ffffffff" align="center" vAlign="middle" autoSize="none" text="✕">
      <relation target="" sidePair="width-width,height-height,center-center,middle-middle"/>
    </text>
  </displayList>
  <Button/>
</component>
```

## 5. 带控制器的组件

```xml
<?xml version="1.0" encoding="utf-8"?>
<component size="750,1334">
  <controller name="phaseCtrl" pages="0,准备,1,编辑,2,猜测,3,结算" selected="0"/>
  <displayList>
    <graph id="n1" name="bg" xy="0,0" size="750,1334" type="rect" lineSize="0" fillColor="#ffF5F0E8"/>
    <!-- 仅第 0 页显示 -->
    <text id="n2" name="prepareText" xy="75,500" size="600,80" fontSize="36" color="#ffFF6B6B" align="center" vAlign="middle" autoSize="none" text="准备开始">
      <gearDisplay controller="phaseCtrl" pages="0"/>
    </text>
  </displayList>
</component>
```

## 6. 带列表的组件

```xml
<?xml version="1.0" encoding="utf-8"?>
<component size="750,1334">
  <displayList>
    <graph id="n1" name="bg" xy="0,0" size="750,1334" type="rect" lineSize="0" fillColor="#ffF5F0E8"/>
    <text id="n2" name="listTitle" xy="50,790" size="200,40" fontSize="20" color="#ff2D3436" align="left" vAlign="middle" autoSize="none" bold="true" text="可用碎片"/>
    <list id="n3" name="itemList" xy="50,840" size="660,280" layout="flow_hz" lineGap="10" colGap="10" defaultItem="ui://gam3pkgxef001"/>
  </displayList>
</component>
```

## 7. 带动效的组件

```xml
<?xml version="1.0" encoding="utf-8"?>
<component size="750,1334">
  <displayList>
    <graph id="n1" name="target" xy="50,320" size="450,450" type="rect" lineSize="2" lineColor="#ffE0E0E0" fillColor="#ffffffff" corner="4"/>
  </displayList>
  <!-- 弹性缩放 -->
  <transition name="lockAnim">
    <item time="0" type="Scale" target="n1" value="1,1"/>
    <item time="0.1" type="Scale" target="n1" value="1.02,1.02"/>
    <item time="0.3" type="Scale" target="n1" value="0.99,0.99"/>
    <item time="0.5" type="Scale" target="n1" value="1,1"/>
  </transition>
  <!-- 左右抖动 -->
  <transition name="wrongAnim">
    <item time="0" type="XY" target="n1" value="50,320"/>
    <item time="0.05" type="XY" target="n1" value="55,320"/>
    <item time="0.1" type="XY" target="n1" value="45,320"/>
    <item time="0.15" type="XY" target="n1" value="55,320"/>
    <item time="0.2" type="XY" target="n1" value="50,320"/>
  </transition>
</component>
```

## 8. 列表项组件

```xml
<?xml version="1.0" encoding="utf-8"?>
<component size="120,120">
  <displayList>
    <graph id="n1" name="bg" xy="0,0" size="120,120" type="rect" lineSize="2" lineColor="#ffE0E0E0" fillColor="#ffffffff" corner="4"/>
    <loader id="n2" name="icon" xy="5,5" size="110,110" align="center" vAlign="middle" fill="scale"/>
  </displayList>
</component>
```
