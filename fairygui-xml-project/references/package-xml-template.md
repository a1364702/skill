# package.xml 完整模板

## 基础包（无图片资源）

```xml
<?xml version="1.0" encoding="utf-8"?>
<packageDescription id="XXXXXXXX" name="包名">
  <resources>
    <component id="XX001" name="Component1.xml" path="/" exported="true"/>
    <component id="XX002" name="Component2.xml" path="/"/>
  </resources>
  <publish name="包名"/>
</packageDescription>
```

## 有图片资源的包

```xml
<?xml version="1.0" encoding="utf-8"?>
<packageDescription id="XXXXXXXX" name="包名">
  <resources>
    <image id="XX001" name="bg.png" path="/" exported="true"/>
    <component id="XX002" name="MainWnd.xml" path="/" exported="true"/>
    <component id="XX003" name="BtnPrimary.xml" path="/" exported="true"/>
  </resources>
  <publish name="包名">
    <atlas name="Default" index="0"/>
  </publish>
</packageDescription>
```

## 属性说明

| 元素 | 属性 | 必填 | 说明 |
|------|------|------|------|
| packageDescription | id | ✅ | 包 ID，8 字符 |
| packageDescription | name | ❌ | 包显示名 |
| component | id | ✅ | 资源 ID，5 字符 |
| component | name | ✅ | 文件名（含 .xml） |
| component | path | ✅ | 路径（根目录 "/"） |
| component | exported | ❌ | 是否允许跨包引用 |
| image | id | ✅ | 资源 ID |
| image | name | ✅ | 文件名 |
| image | path | ✅ | 路径 |
| image | exported | ❌ | 是否允许跨包引用 |
| publish | name | ❌ | 发布包名 |
| atlas | name | ❌ | 图集名 |
| atlas | index | ❌ | 图集索引 |
