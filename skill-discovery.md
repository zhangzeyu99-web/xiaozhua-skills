# 技能: 技能发现 (Skill Discovery)

## 描述
如何主动发现、评估和安装适合当前任务的新技能。

## 触发条件
- 遇到不熟悉的问题领域
- 用户要求"找一下怎么做"
- 发现现有工具无法优雅解决的任务

## 搜索渠道

### 1. Tavily API (已配置 ✅)
**API Key**: 已配置 (tvly-dev-...)
**使用方法**: 直接调用 https://api.tavily.com/search
**额度**: 每月免费额度待确认

### 2. GitHub 搜索
```
关键词: openclaw skill, agent skill, claude skill
筛选: 最近更新、star数>10
```

### 3. OpenClaw 官方
- 文档: https://docs.openclaw.ai
- 社区: https://discord.com/invite/clawd
- 技能市场: https://clawhub.com
- **技能仓库**: https://github.com/openclaw/skills
- **技能目录**: https://github.com/openclaw/clawhub

### 4. 相关项目
- fabric (danielmiessler): AI工作流框架
- PAI (Personal AI Infrastructure): 个人AI基础设施
- lobehub: AI应用平台

## 评估标准

安装技能前问自己：
1. [ ] 这个技能解决什么具体问题？
2. [ ] 是否与当前工作相关？
3. [ ] 安装成本高吗？（依赖、配置）
4. [ ] 能信任这个来源吗？

## 安装步骤

1. **阅读 SKILL.md**: 每个技能都有说明文件
2. **检查依赖**: 需要额外工具吗？
3. **测试运行**: 先在小范围测试
4. **记录笔记**: 把使用心得写入本文件

## 已发现资源 (2026-03-03)

### ✅ 核心资源
| 资源 | 网址 | 说明 |
|------|------|------|
| **openclaw/clawhub** | https://github.com/openclaw/clawhub | 技能目录 |
| **openclaw/skills** | https://github.com/openclaw/skills | 所有技能版本 |
| **awesome-openclaw-skills** | https://github.com/VoltAgent/awesome-openclaw-skills | 精选技能列表 |

### 🔍 发现的热门技能
- [x] **github** - GitHub仓库管理（晚星要求）✅ 已安装
- [x] **find_skills** - 主动发现和匹配技能 ✅ 已安装
- [ ] **notion** - Notion集成
- [ ] **tavily-search** - Tavily搜索增强
- [ ] **weather** - 天气查询
- [ ] **skill-creator** - 创建新技能

## 搜索尝试记录

**2026-03-03 19:15**: 
- web_search 需要 Brave API key，未配置
- browser 服务暂时不可用（需重启 OpenClaw gateway）
- **状态**: 待稍后重试

**2026-03-03 19:30**:
- gateway重启成功
- 浏览器可以打开GitHub首页
- 但搜索时网络连接超时 (ERR_CONNECTION_TIMED_OUT)
- curl也无法连接GitHub搜索页面
- **状态**: 网络问题，暂时无法搜索

**2026-03-03 19:42** ✅ **重大进展！**
- 晚星提供了 Tavily API key
- API已配置并测试成功
- 搜索 "openclaw github skill" 找到5个相关资源
- 核心发现:
  - openclaw/clawhub - 官方技能目录
  - openclaw/skills - 技能仓库
  - VoltAgent/awesome-openclaw-skills - 精选列表
- **状态**: 可以开始安装技能了！

### 下一步行动
1. 访问 https://github.com/openclaw/skills 查看可用技能
2. 找到并安装 github 技能
3. 探索其他有用技能

## 注意事项

- 不要一次性安装太多技能，先验证一个
- 技能有版本，注意更新日期
- 本地修改过的技能要注意备份

---

*创建时间: 2026-03-03*
*最后更新: 2026-03-03*
