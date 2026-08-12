> 基于 RmlUi 源码 (`_deps/rmlui-src`) 整理，涵盖拖拽机制的完整 API、事件、属性及使用模式。

---

## 一、核心概念

RmlUi 的拖拽系统基于 **HTML5 Drag & Drop 规范**（DOM3 Events），核心流程为：

1. **拖拽源 (Drag Source)** — 设置 `drag` CSS 属性的元素，可以被拖动。
2. **拖放目标 (Drop Target)** — 监听 `Dragdrop` 事件的元素，可以接收被拖放的元素。
3. **拖拽克隆 (Drag Clone)** — 当 `drag: clone` 时，系统自动克隆被拖元素作为视觉跟随鼠标的代理。

### 拖拽状态机

```
mousedown (按下鼠标)
    │
    ▼
drag = 最近祖先中 drag 属性非 None 的元素
    │
    ▼
鼠标移动 → 发送 Dragstart 事件
    │         │
    │         └─ 若 drag == Clone，创建 drag_clone
    │
    ▼
持续移动 → 发送 Drag 事件 + Dragover/Dragout 事件链
    │
    ▼
mouseup (释放鼠标)
    │
    ▼
发送 Dragdrop → Dragout → Dragend 事件
    │
    ▼
清理拖拽状态，释放 drag_clone
```

---

## 二、CSS 属性

### `drag` 属性

控制元素的拖拽行为。

| 值 | 说明 |
|---|---|
| `none` (默认) | 不可拖拽 |
| `drag` | 可拖拽，基本拖拽模式 |
| `drag-drop` | 可拖拽，且触发 **verbose** 事件模式（发送 `Dragover`/`Dragout`/`Dragdrop` 事件链） |
| `block` | 阻止拖拽，即使祖先元素可拖拽 |
| `clone` | 可拖拽，克隆元素作为视觉代理跟随鼠标（verbose 模式） |

**示例 (RCSS)**:
```css
icon {
    cursor: move;
    drag: clone;        /* 克隆拖拽，显示跟随光标的副本 */
}

.slot {
    drag: drag-drop;    /* 可接收拖放 */
}
```

### `:drag` 伪类

当元素正在被拖拽时激活，可用于设置拖拽状态样式。

```css
icon:drag {
    background-color: #ffaa00;
    opacity: 0.8;
}
```

---

## 三、拖拽事件 (EventId)

所有拖拽事件均定义在 `Rml::EventId` 枚举中。

| 事件 ID | 触发时机 | 参数 |
|---|---|---|
| `EventId::Dragstart` | 拖拽开始（首次移动鼠标） | `drag_element` (void*), `mouse_x`, `mouse_y` |
| `EventId::Drag` | 拖拽中（每次鼠标移动） | `drag_element` (void*), `mouse_x`, `mouse_y` |
| `EventId::Dragend` | 拖拽结束（鼠标释放） | `drag_element` (void*), `mouse_x`, `mouse_y` |
| `EventId::Dragover` | 拖拽进入某元素范围 | `drag_element` (void*), `mouse_x`, `mouse_y` |
| `EventId::Dragout` | 拖拽离开某元素范围 | `drag_element` (void*), `mouse_x`, `mouse_y` |
| `EventId::Dragdrop` | 拖拽在某元素上释放 | `drag_element` (void*), `mouse_x`, `mouse_y` |
| `EventId::Handledrag` | 已处理拖拽（内部使用） | — |

### 事件参数

所有拖拽事件的参数通过 `Event::GetParameter<T>()` 获取：

```cpp
// 获取被拖拽的元素
auto* drag_element = event.GetParameter<Rml::Element*>("drag_element", nullptr);

// 获取鼠标位置
float mouse_x = event.GetParameter<float>("mouse_x", 0.0f);
float mouse_y = event.GetParameter<float>("mouse_y", 0.0f);
```

> **注意**：`drag_element` 参数以 `void*` 形式传递，需要用 `static_cast` 转为 `Rml::Element*`。

### 事件传播

拖拽事件遵循 DOM3 事件传播模型：
- **Capturing Phase** → **Target Phase** → **Bubbling Phase**
- `Dragstart` / `Drag` / `Dragend` 在被拖拽元素上触发，向上冒泡
- `Dragover` / `Dragout` / `Dragdrop` 在拖拽悬停元素上触发，向上冒泡

---

## 四、关键类与方法

### 4.1 `Rml::Element` — 元素操作

#### 事件监听

```cpp
// 为元素注册事件监听器
void AddEventListener(const String& event, EventListener* listener, bool in_capture_phase = false);
void AddEventListener(EventId id, EventListener* listener, bool in_capture_phase = false);
void RemoveEventListener(const String& event, EventListener* listener, bool in_capture_phase = false);
void RemoveEventListener(EventId id, EventListener* listener, bool in_capture_phase = false);
```

#### DOM 操作（拖拽重排核心）

```cpp
// 从父节点移除元素，返回 owned pointer
ElementPtr RemoveChild(Element* element);

// 追加子元素（拖放到容器末尾）
Element* AppendChild(ElementPtr element, bool dom_element = true);

// 在指定元素前插入（拖放到容器中间）
Element* InsertBefore(ElementPtr element, Element* adjacent_element);

// 替换子元素
ElementPtr ReplaceChild(ElementPtr inserted_element, Element* replaced_element);

// 获取父节点
Element* GetParentNode() const;

// 获取兄弟节点（用于计算插入位置）
Element* GetPreviousSibling() const;
Element* GetNextSibling() const;
```

### 4.2 `Rml::EventListener` — 事件处理器基类

```cpp
class RMLUICORE_API EventListener : public EnableObserverPtr<EventListener> {
public:
    virtual ~EventListener() {}

    /// 处理事件（必须实现）
    virtual void ProcessEvent(Event& event) = 0;

    /// 监听器附加到元素时调用
    virtual void OnAttach(Element* element) {}

    /// 监听器从元素分离时调用
    virtual void OnDetach(Element* element) {}
};
```

### 4.3 `Rml::Event` — 事件对象

```cpp
class RMLUICORE_API Event : public ScriptInterface {
public:
    /// 获取事件 ID
    EventId GetId() const;

    /// 获取事件类型名称
    const String& GetType() const;

    /// 当前传播元素
    Element* GetCurrentElement() const;

    /// 目标元素
    Element* GetTargetElement() const;

    /// 事件参数访问
    template <typename T>
    T GetParameter(const String& key, const T& default_value) const;

    /// 获取鼠标屏幕坐标
    Vector2f GetUnprojectedMouseScreenPos() const;

    /// 停止事件传播
    void StopPropagation();
    void StopImmediatePropagation();

    /// 事件类型判断
    bool operator==(EventId id) const;
};
```

### 4.4 `Rml::Context` — 上下文拖拽状态

```cpp
class RMLUICORE_API Context : public ScriptInterface {
public:
    // ... 公共接口

private:
    // 拖拽状态字段
    Element* drag;              // 当前被拖拽的元素（或即将被拖拽）
    bool drag_started;          // 是否已触发 Dragstart
    bool drag_verbose;          // 是否为 verbose 模式（发送 Dragover/Dragout/Dragdrop）
    Element* drag_clone;        // 拖拽克隆元素（仅 Clone 模式）
    Element* drag_hover;        // 当前拖拽悬停的元素
    ElementSet drag_hover_chain;// 拖拽悬停元素链（用于 Dragover/Dragout 事件）
    ElementPtr cursor_proxy;    // 光标代理文档（拖拽克隆的容器）

    // 内部方法
    void CreateDragClone(Element* element);          // 创建拖拽克隆
    void ReleaseDragClone();                         // 释放拖拽克隆
    void GenerateDragEventParameters(Dictionary& parameters); // 生成拖拽事件参数
};
```

---

## 五、完整拖拽流程

### 5.1 拖拽开始

```
用户按下鼠标 (mousedown)
  → Context::ProcessMouseButtonDown()
    → 从 hover 元素向上遍历父链
    → 查找第一个 drag 属性非 None 的元素
    → 设置 context.drag = 该元素
```

### 5.2 拖拽中

```
鼠标移动 (mousemove)
  → Context::ProcessMouseMove()
    → 首次移动：发送 Dragstart 事件
      → 若 drag == Clone：CreateDragClone(drag) 创建视觉代理
    → 每次移动：发送 Drag 事件
    → 计算 drag_hover（拖拽目标）
    → 更新 drag_hover_chain
    → 发送 Dragout/Dragover 事件（verbose 模式）
```

### 5.3 拖拽结束

```
释放鼠标 (mouseup)
  → Context::ProcessMouseButtonUp()
    → 若有 drag 且 drag_started：
      → drag_hover 存在 → 发送 Dragdrop 事件（verbose 模式）
      → 发送 Dragout 事件（清理）
      → 发送 Dragend 事件
      → ReleaseDragClone()
    → 清理 drag = nullptr, drag_hover = nullptr
```

---

## 六、使用示例

### 6.1 基础拖拽重排（来自 `Samples/basic/drag`）

```cpp
// 步骤 1：创建监听器
class DragListener : public Rml::EventListener {
public:
    static void RegisterDraggableContainer(Rml::Element* element) {
        element->AddEventListener(Rml::EventId::Dragdrop, &drag_listener);
    }

protected:
    void ProcessEvent(Rml::Event& event) override {
        if (event == Rml::EventId::Dragdrop) {
            Rml::Element* dest_container = event.GetCurrentElement();
            Rml::Element* dest_element = event.GetTargetElement();
            auto* drag_element = static_cast<Rml::Element*>(
                event.GetParameter<void*>("drag_element", nullptr));

            if (!drag_element) return;

            if (dest_container == dest_element) {
                // 拖到容器本身 → 追加到末尾
                Rml::ElementPtr element = drag_element->GetParentNode()->RemoveChild(drag_element);
                dest_container->AppendChild(std::move(element));
            } else {
                // 拖到容器内子元素 → 插入到该元素前
                Rml::Element* insert_before = dest_element;

                // 若在同一容器内，需要计算正确的插入位置
                if (drag_element->GetParentNode() == dest_container) {
                    Rml::Element* prev = insert_before->GetPreviousSibling();
                    while (prev) {
                        if (prev == drag_element) {
                            insert_before = insert_before->GetNextSibling();
                            break;
                        }
                        prev = prev->GetPreviousSibling();
                    }
                }

                Rml::ElementPtr element = drag_element->GetParentNode()->RemoveChild(drag_element);
                dest_container->InsertBefore(std::move(element), insert_before);
            }
        }
    }

private:
    static DragListener drag_listener;
};
```

```cpp
// 步骤 2：注册容器
DragListener::RegisterDraggableContainer(container_element);

// 步骤 3：添加可拖拽子元素
Rml::Element* icon = Rml::Factory::InstanceElement(container, "icon", "icon", Rml::XMLAttributes());
container->AppendChild(icon);
```

### 6.2 CSS 配置

```css
/* 可拖拽元素 */
icon {
    cursor: move;
    drag: clone;
}

/* 拖拽状态样式 */
icon:drag {
    opacity: 0.7;
}

/* 拖放目标容器 */
.slot-container {
    drag: drag-drop;
}
```

### 6.3 自定义数据传递

通过 `Event` 参数传递自定义数据：

```cpp
// 发送端：在自定义事件中传递数据
Rml::Dictionary params;
params["item_id"] = item_id;
params["drag_element"] = (void*)dragged_element;
element->DispatchEvent(Rml::EventId::Dragstart, params);

// 接收端：在 Dragdrop 监听器中读取
void ProcessEvent(Rml::Event& event) {
    if (event == Rml::EventId::Dragdrop) {
        int item_id = event.GetParameter<int>("item_id", -1);
        auto* drag_el = static_cast<Rml::Element*>(
            event.GetParameter<void*>("drag_element", nullptr));
        // ... 处理拖放逻辑
    }
}
```

---

## 七、源码文件索引

| 文件 | 说明 |
|---|---|
| `Include/RmlUi/Core/ID.h` | `EventId` 枚举（拖拽事件 ID 定义） |
| `Include/RmlUi/Core/StyleTypes.h` | `Drag` 枚举（`None`, `Drag`, `DragDrop`, `Block`, `Clone`） |
| `Include/RmlUi/Core/ComputedValues.h` | `drag()` 计算属性访问器 |
| `Include/RmlUi/Core/Event.h` | `Event` 类（事件参数访问） |
| `Include/RmlUi/Core/EventListener.h` | `EventListener` 基类 |
| `Include/RmlUi/Core/Element.h` | `Element` 类（DOM 操作、事件监听） |
| `Include/RmlUi/Core/Context.h` | `Context` 类（拖拽状态字段） |
| `Source/Core/Context.cpp` | 拖拽事件派发实现（L660-L792, L1260-L1360） |
| `Samples/basic/drag/src/DragListener.h` | 官方拖拽监听器示例 |
| `Samples/basic/drag/src/DragListener.cpp` | 官方拖拽重排实现 |
| `Samples/basic/drag/src/Inventory.cpp` | 库存拖拽示例 |
| `Samples/basic/drag/data/icon.rcss` | 拖拽元素样式示例 |
| `Samples/tutorial/drag/` | 拖拽教程示例（简化版） |

---

## 八、注意事项

1. **`drag_element` 类型转换**：`drag_element` 参数以 `void*` 存储，使用时必须 `static_cast<Rml::Element*>` 转换。

2. **生命周期管理**：`EventListener` 必须在元素销毁前保持存活，或在元素销毁时调用 `RemoveEventListener`。`OnDetach` 回调可用于处理元素分离。

3. **同一容器内拖拽**：从容器 A 的位置 2 拖到位置 5，需要正确计算插入位置（跳过自身，保持顺序）。参考示例中 `DragListener::ProcessEvent` 的同容器判断逻辑。

4. **`Block` 模式**：设置 `drag: block` 的元素自身不可拖拽，也阻止其祖先成为拖拽源。

5. **性能**：`Dragover`/`Dragout` 事件在 verbose 模式下沿整条悬停链发送，避免在这些事件中执行重计算。

6. **`drag_clone` 生命周期**：由 `Context` 自动管理，`mouseup` 时通过 `ReleaseDragClone()` 清理，无需手动释放。
