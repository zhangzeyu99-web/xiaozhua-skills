---
name: file-edit-troubleshoot
description: "解决文件编辑失败、编码问题、中文乱码等常见文件操作问题"
---

# 技能: 文件编辑故障排查

## 问题场景

### 场景1: Edit 操作失败
**症状**: `edit` 工具报错 "Could not find the exact text"

**原因**: 
- `edit` 要求 `old_text` 必须**完全匹配**（包括空格、换行、隐藏字符）
- 文件内容可能有不可见字符差异
- 中文编码问题导致字符不匹配

**解决方案**:
```powershell
# ❌ 避免: 使用 edit 尝试匹配可能失败
edit file.md --old "可能有隐藏差异的文本"

# ✅ 推荐: 使用 write 重写整个文件
read file.md  # 先读取内容
# 在内存中修改
write file.md --content "完整新内容"  # 重写
```

---

### 场景2: 中文乱码
**症状**: 文件中文字符显示为乱码（如 "����"）

**原因**:
- PowerShell 默认编码不是 UTF-8
- `Add-Content` 或其他命令编码处理不当

**解决方案**:
```powershell
# ❌ 避免: Add-Content 可能导致编码问题
Add-Content file.md "中文内容"

# ✅ 推荐: 使用 write 工具指定 UTF-8
write file.md --content "中文内容"

# ✅ 或: PowerShell 中明确指定编码
"中文内容" | Out-File file.md -Encoding UTF8
```

---

### 场景3: 追加内容失败
**症状**: 使用 `Add-Content` 或类似命令追加内容时出错

**原因**:
- 路径中有特殊字符
- 编码问题
- 文件被占用

**解决方案**:
```powershell
# 方案1: 先读再写（推荐）
$content = read file.md
$newContent = $content + "`n`n### 新内容"
write file.md --content $newContent

# 方案2: 使用 exec 执行 PowerShell 时指定编码
exec --command "Add-Content -Path file.md -Value '内容' -Encoding UTF8"
```

---

## 最佳实践

### 1. 优先使用 write 而非 edit
| 场景 | 推荐工具 | 原因 |
|------|----------|------|
| 小修改 | `edit` | 只有确定文本完全匹配时用 |
| 大修改 | `write` | 重写整个文件，避免匹配问题 |
| 中文内容 | `write` | 确保 UTF-8 编码 |

### 2. 处理中文文件的标准流程
```
1. read 读取文件
2. 在 AI 内存中修改内容
3. write 重写整个文件（确保 UTF-8）
4. read 再次验证
```

### 3. 避免使用 PowerShell 文件操作
以下命令容易出问题：
- ❌ `Add-Content` - 编码问题
- ❌ `Set-Content` - 可能改变编码
- ❌ `Out-File` - 默认不是 UTF-8

优先使用 `write` 工具。

---

## 实战案例

### 案例: MEMORY.md 编辑失败
**问题**: `edit` 操作失败，无法更新备份系统信息

**解决过程**:
```powershell
# 步骤1: 读取当前内容
read MEMORY.md

# 步骤2: 在记忆中修改内容（添加备份系统部分）

# 步骤3: 使用 write 重写整个文件
write MEMORY.md --content "# 🧠 小爪的长期记忆

---

## 🐾 我是谁
...（完整内容）

## 💾 备份系统
...（新增内容）

---

_更新日期：2026-03-03_"

# 步骤4: 验证
read MEMORY.md
```

**结果**: ✅ 成功更新，无乱码，无匹配错误

---

## 快速参考

| 问题 | 快速解决 |
|------|----------|
| edit 失败 | 改用 write 重写 |
| 中文乱码 | 用 write 工具，确保 UTF-8 |
| 追加内容 | 先读再写，不要直接追加 |
| 编码不确定 | 统一使用 write 工具 |

---

_经验来源: 2026-03-03 MEMORY.md 编辑修复_
_教训: PowerShell 文件操作容易有编码问题，优先使用 write 工具_
