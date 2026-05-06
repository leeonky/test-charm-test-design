## 重新整理：17种类型获取 getter/setter/field 策略

| # | 类型 | getMethods/getFields 来源 | 需要 named 追溯？ | 追溯原因 |
|---|------|--------------------------|-----------------|---------|
| 1 | POJO | `class` 自身 | 否 | — |
| 2 | static nested class | `class` 自身 | 否 | — |
| 3 | non-static inner class | `class` 自身 | 否 | 过滤 `this$0` 字段 |
| 4 | enum（无body） | `class` 自身 | 否 | — |
| 5 | anon subclass of concrete | `class` 自身（getMethods 含父类） | **是** | 缓存 key 无意义 |
| 6 | anon subclass of abstract | `class` 自身（getMethods 含父类） | **是** | 缓存 key 无意义 |
| 7 | enum 含 body 的常量 | `class` 自身（getMethods 含 MyEnum） | **是** | 缓存 key 无意义 |
| 8 | local extends class | `class` 自身（getMethods 含父类） | **是** | 缓存 key 无意义 |
| 9 | anon impl interface | `class` 自身（getMethods 含接口方法） | **是** | 缓存 key 无意义 |
| 10 | local impl interface | `class` 自身（getMethods 含接口方法） | **是** | 缓存 key 无意义 |
| 11 | lambda | `class` 自身（getMethods 含接口方法） | **是** | 缓存 key 无意义 |
| 12 | method reference | `class` 自身（getMethods 含接口方法） | **是** | 缓存 key 无意义 |
| 13 | JDK Proxy（单接口） | **必须用 interfaces**，不能用 class | **是** | `proxyClass.getMethods()` 混入 Proxy 静态方法 |
| 14 | JDK Proxy（多接口） | **必须用所有 interfaces 合并** | **是** | 同上，且多接口需要全收集 |
| 15 | ByteBuddy 生成类 | `class` 自身（getMethods 含父类） | **是** | 缓存 key 无意义 |
| 16 | ByteBuddy impl interface | `class` 自身（getMethods 含接口方法） | **是** | 缓存 key 无意义 |
| 17 | CGLIB proxy | `class` 自身（getMethods 含父类） | **是** | 缓存 key 无意义 |

---

## 结论

**只有 JDK Proxy（13、14）** 在属性收集上需要特殊处理（用 interfaces 而非 class 本身）。

其余所有"怪异类型"（5-12, 15-17）：
- `getMethods()` / `getFields()` **直接用 class 自身即可**，已自动向上遍历
- `named` 追溯**只服务于 instanceCache 的 key**，不影响属性收集


现在基于已有测试 + 系统梳理，列出完整场景：

---

## 一、字段（Field）

| # | 场景 | Reader | Writer | 现有测试 |
|---|------|--------|--------|---------|
| F1 | public 实例字段 | ✅ | ✅ | ✅ |
| F2 | public final 实例字段 | ✅ | ❌ | ✅ |
| F3 | private 实例字段 | ❌ | ❌ | ✅ |
| F4 | protected 实例字段 | ❌ | ❌ | ❌ 缺 |
| F5 | package-private 实例字段 | ❌ | ❌ | ❌ 缺 |
| F6 | public static 字段 | ✅ | ✅ | ✅(SearchProperty) |
| F7 | public static final 常量 | ✅ | ❌ | ❌ 缺 |
| F8 | 父类 public 字段（子类继承） | ✅ | ✅ | ✅ |
| F9 | 子类字段遮蔽父类同名字段 | 子类优先 | 子类优先 | ✅ |
| F10 | 泛型字段 `List<Long>` | ✅(含泛型信息) | ✅ | ✅ |
| F11 | 嵌套泛型 `List<List<Long>>` | ✅ | ✅ | ✅ |
| F12 | 未指定泛型 `List` | ✅(无泛型) | ✅ | ✅ |

---

## 二、Getter 方法

| # | 场景 | 可发现 | 现有测试 |
|---|------|--------|---------|
| G1 | `public T getXxx()` | ✅ | ✅ |
| G2 | `public boolean isXxx()` | ✅ | ✅ |
| G3 | `public Boolean isXxx()` 包装类 | ❌ | ✅ |
| G4 | `public Class<?> getClass()` 来自 Object | ❌ 不在 readers / ✅ 可通过 getPropertyValue("class") | ✅ |
| G5 | `public static T getXxx()` | ❌ | ✅ |
| G6 | protected / package-private getter | ❌ | ❌ 缺 |
| G7 | 父类 getter 子类继承 | ✅ | ✅(SearchProperty) |
| G8 | 子类 override 父类 getter（同名） | 子类优先 | ✅(SearchProperty) |
| G9 | getter 与 field 同名（getter 优先） | getter 优先 | ✅ |
| G10 | 接口 default method getter | ✅ | ❌ 缺 |
| G11 | 接口 static method getter | ❌ | ❌ 缺 |
| G12 | `get()` 无属性名（空名） | ❓ | ❌ 缺 |
| G13 | `getURL()` 全大写后缀 | 属性名 `uRL` | ❌ 缺 |
| G14 | `getA()` 单字符 | 属性名 `a` | ❌ 缺 |
| G15 | Lombok `@Getter` | ✅ | ❌ 缺 |
| G16 | 带 throws 声明的 getter | ✅ | ❌ 缺 |
| G17 | Record 的 accessor `name()` 而非 `getName()` | ❌(不符合命名规范) | ❌ 缺 |

---

## 三、Setter 方法

| # | 场景 | 可发现 | 现有测试 |
|---|------|--------|---------|
| S1 | `public void setXxx(T v)` | ✅ | ✅ |
| S2 | `public T setXxx(T v)` 返回 this（fluent） | ✅ | ✅(Lombok chain) |
| S3 | `public static void setXxx(T v)` | ❌ | ✅ |
| S4 | protected / package-private setter | ❌ | ❌ 缺 |
| S5 | 父类 setter 子类继承 | ✅ | ✅(SearchProperty) |
| S6 | 子类 override 父类 setter（同名） | 子类优先 | ✅(SearchProperty) |
| S7 | setter 与 field 同名（setter 优先） | setter 优先 | ✅ |
| S8 | `setXxx(T a, T b)` 多参数 | ❌ | ❌ 缺 |
| S9 | `setXxx(T... args)` 可变参数 | ⚠️ 算 1 参数，**可能误匹配** | ❌ 缺 |
| S10 | `set()` 无属性名（空名） | ❓ | ❌ 缺 |
| S11 | Lombok `@Setter` | ✅ | ✅(PropertyTest) |
| S12 | setter 无对应 getter/field（孤立 setter） | ✅(在 writers 里) | ✅ |
| S13 | 接口 default method setter | ✅ | ❌ 缺 |

---

## 四、getter + field + setter 组合优先级

| # | 场景 | 期望 | 现有测试 |
|---|------|------|---------|
| C1 | 只有 field | read via field / write via field | ✅ |
| C2 | 只有 getter | read via getter / no writer | ✅ |
| C3 | 只有 setter | no reader / write via setter | ✅ |
| C4 | field + getter 同名 | read: getter 优先 | ✅ |
| C5 | field + setter 同名 | write: setter 优先 | ✅ |
| C6 | getter + setter 配对，无 field | read/write via method | ✅ |
| C7 | getter 无配对 setter，有同名 field | write via field | ❌ 缺 |

---

**最值得关注的遗漏场景（有实际风险）：**
- **S9 varargs 误匹配**（`setFoo(T... args)` 被识别为 setter）
- **G12/S10 空名**（`get()` / `set()` 产生空字符串属性名）
- **G10 接口 default getter**（对即将实现的 proxy 功能很重要）



以下是 `BeanClass<T>` 目前对 Bean 属性提供的操作：

---

## 属性读取

| 方法 | 说明 |
|------|------|
| `getPropertyValue(bean, property)` | 读取单个属性值 |
| `getPropertyReader(property)` | 获取单个属性的 Reader |
| `getPropertyReaders()` | 获取所有属性名→Reader 的 Map |
| `getPropertyChainValue(bean, chain)` | 按链式路径读值，如 `"a.b.c"` |
| `getPropertyChainReader(chain)` | 获取链式路径末端的 Reader |

---

## 属性写入

| 方法 | 说明 |
|------|------|
| `setPropertyValue(bean, property, value)` | 写入单个属性值（含类型转换） |
| `getPropertyWriter(property)` | 获取单个属性的 Writer |
| `getPropertyWriters()` | 获取所有属性名→Writer 的 Map |

---

## 属性元信息

| 方法 | 说明 |
|------|------|
| `getProperty(name)` | 获取包含 Reader+Writer+类型的 Property 对象 |
| `getProperties()` | 获取所有 Property 的 Map |

---

## 实例创建

| 方法 | 说明 |
|------|------|
| `newInstance(args...)` | 通过反射调用构造器创建实例 |
| `createDefault()` | 创建类型的零值（null/0/false） |
| `createCollection(elements)` | 创建适配该类型的集合实例 |

---

## 类型辅助

| 方法 | 说明 |
|------|------|
| `create(Class)` / `createFrom(instance)` | 工厂方法（缓存） |
| `getClass(instance)` | 获取实例的运行时 Class（static 工具方法） |
| `cast(value, type)` | 安全类型转换（Optional） |
| `normalize(object)` | 递归转为 Map/List/基本类型的结构 |
| `isCollection()` / `isInstance()` / `isInheritedFrom()` / `is()` | 类型判断 |
| `getSuper(target)` | 在继承体系中找指定父类的 BeanClass |
| `getElementType()` / `getElementOrPropertyType()` | 集合/数组元素类型 |
| `getTypeArguments(position)` / `hasTypeArguments()` | 泛型参数（GenericBeanClass 实现） |
| `annotation(cls)` / `getAnnotation(cls)` | 类上的注解 |

---

**核心缺口**（即将实现的）：接口/抽象类无法 `newInstance()`，`setPropertyValue` 无法作用于代理实例的 getter 返回值。

