---
name: New Elder Visual Experience
colors:
  surface: '#FAFAF7'
  surface-dim: '#E8E5DD'
  surface-bright: '#FFFFFF'
  surface-container-lowest: '#FFFFFF'
  surface-container-low: '#F5F4EF'
  surface-container: '#EEECE4'
  surface-container-high: '#E4E0D6'
  surface-container-highest: '#D8D2C4'
  on-surface: '#1F2423'
  on-surface-variant: '#5E6663'
  inverse-surface: '#24312F'
  inverse-on-surface: '#F8FAF7'
  outline: '#7D8783'
  outline-variant: '#C7CEC9'
  surface-tint: '#2F766D'
  primary: '#2F766D'
  on-primary: '#FFFFFF'
  primary-container: '#D8EEE9'
  on-primary-container: '#173B36'
  inverse-primary: '#9DD8CF'
  secondary: '#6C6254'
  on-secondary: '#FFFFFF'
  secondary-container: '#EEE4D5'
  on-secondary-container: '#342D24'
  tertiary: '#8A5B31'
  on-tertiary: '#FFFFFF'
  tertiary-container: '#F7E2C8'
  on-tertiary-container: '#3F2611'
  error: '#B42318'
  on-error: '#FFFFFF'
  error-container: '#FDE2DE'
  on-error-container: '#6F120B'
  success: '#287A3E'
  warning: '#A96012'
  info: '#3F6F9F'
  disabled: '#B8C0BC'
  background: '#FAFAF7'
  on-background: '#1F2423'
  surface-variant: '#E4E8E4'
typography:
  display-lg:
    fontFamily: Noto Sans SC
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: '0'
  headline-md:
    fontFamily: Noto Sans SC
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 38px
    letterSpacing: '0'
  title-md:
    fontFamily: Noto Sans SC
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: '0'
  body-base:
    fontFamily: Noto Sans SC
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 29px
    letterSpacing: '0'
  body-large:
    fontFamily: Noto Sans SC
    fontSize: 20px
    fontWeight: '400'
    lineHeight: 32px
    letterSpacing: '0'
  label:
    fontFamily: Noto Sans SC
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: '0'
  numeric:
    fontFamily: DIN Alternate
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: '0'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.25rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  gutter: 24px
  margin-mobile: 20px
  margin-tablet: 32px
  margin-desktop: 48px
---

# Design System: New Elder Visual Experience

## 1. Visual Theme & Atmosphere

这套界面应当像“可信的生活服务工作台”，而不是医疗化、儿童化或营销化的老人产品。整体气质是成熟、安静、清楚、有温度：视觉密度保持 daily app balanced，信息分区明确，留白足够但不空泛，所有屏幕都先帮助用户理解“我在哪里、现在要做什么、点错能不能退”。

设计语言应当呈现新老人仍有判断力、审美和选择权。人物、图片和文案都避免病弱叙事；界面使用真实生活场景、清晰状态、稳定路径和可见帮助入口来建立信任。动效克制，主要服务操作反馈、状态变化和空间关系，不使用自动轮播、强视差、闪烁警告或倒计时压迫。

**Key Characteristics:**
- 成熟、清爽、真实，不幼态化，不病弱化。
- 中低密度信息架构，首屏只保留主任务、关键风险和帮助入口。
- 一个屏幕只允许一个主动作，次动作弱化但可见。
- 颜色、文字、图标和形状共同表达状态，不只依赖颜色。
- 关键流程必须可截图、可恢复、可求助。

## 2. Color Palette & Roles

### Primary Foundation

- **Soft Porcelain Canvas** (#FAFAF7) - 主背景色，比纯白更温和，但保持高亮度和清洁感。
- **Clear White Surface** (#FFFFFF) - 表单、结果页、确认区和高优先级卡片表面。
- **Quiet Warm Surface** (#F5F4EF) - 次级内容区、列表底色和分组背景。
- **Measured Divider** (#C7CEC9) - 分割线、输入框边界、低强调结构线。

### Accent & Interactive

- **Trust Teal** (#2F766D) - 唯一主品牌交互色，用于 primary button、选中态、焦点环和关键链接。
- **Soft Teal Container** (#D8EEE9) - 已选中、轻量提示、主色低强调背景。
- **Grounded Taupe** (#6C6254) - 次按钮、辅助动作和非主导导航。
- **Warm Attention Amber** (#8A5B31) - 需要注意但不是危险的规则、提示和确认前提醒。

### Typography & Text Hierarchy

- **Deep Human Ink** (#1F2423) - 主标题、正文、按钮文字，避免纯黑造成硬压迫。
- **Readable Slate Gray** (#5E6663) - 辅助说明、元信息、次级标签。
- **Disabled Mist** (#B8C0BC) - 禁用状态，但禁用原因必须用可读文字说明。
- **Inverse Porcelain** (#F8FAF7) - 深色背景上的正文和按钮文字。

### Functional States

- **Recovery Green** (#287A3E) - 成功、已完成、可恢复状态。
- **Caution Amber** (#A96012) - 待确认、注意、规则变更、库存/名额提醒。
- **Clear Info Blue** (#3F6F9F) - 中性信息、进度、系统说明。
- **Direct Error Red** (#B42318) - 错误、危险、不可逆风险。不得用于促销、折扣或营销。

## 3. Typography Rules

**Primary Font Family:** Noto Sans SC  
**Character:** 现代中文无衬线，字面稳定，适合长文本阅读、按钮和表单；不使用夸张字形，不使用装饰性字体。

### Hierarchy & Weights

- **Display Headlines:** 40px, weight 700, line-height 52px。只用于真正的页面主标题或关键结果页，不用于卡片内部。
- **Page Headlines:** 28px, weight 700, line-height 38px。用于页面标题、确认页标题、结果页状态。
- **Section Titles:** 22px, weight 600, line-height 32px。用于信息分组、卡片标题、表单步骤标题。
- **Body Text:** 18px, weight 400, line-height 29px。默认正文不低于 17px，长辈强化模式使用 20px 正文。
- **Labels & Buttons:** 16px, weight 600, line-height 24px。按钮文案允许换行，但不得截断。
- **Numbers & Amounts:** DIN Alternate or system numeric, 24-32px, weight 700。金额、日期、编号必须与单位和说明保持同组显示。
- **Small Text:** 仅用于非关键元信息，最小 15px。价格、退款、授权、风险不得使用 small text。

### Spacing Principles

- 中文正文行高保持 1.5-1.7，短按钮和标签保持 1.4-1.5。
- 字间距保持 0，不使用负字距。
- 说明性文本最大行长控制在 18-35 个中文字符。
- 标题和正文之间至少 8px；不同信息组之间至少 16px；高风险信息和提交按钮之间至少 16px。

## 4. Component Stylings

### Buttons

- **Shape:** Subtly rounded rectangle, 8px radius。成熟、稳定，不使用胶囊按钮作为默认主按钮。
- **Primary Button:** Trust Teal (#2F766D) 填充，白色文字，最小高度 48px；长辈强化模式主入口可到 56-60px。
- **Secondary Button:** 白底或透明底，Trust Teal 文本和 1px 边框；视觉权重明显低于主按钮。
- **Destructive Button:** Direct Error Red (#B42318)，必须远离主确认按钮；R2-R4 风险动作需要二次确认。
- **Disabled Button:** 使用 Disabled Mist (#B8C0BC)，旁边或下方必须说明禁用原因。
- **Interaction:** 按下态使用轻微向下位移或颜色加深，100-200ms；加载态防重复提交并显示正在做什么。

### Cards & Containers

- **Shape:** Cards use 12px radius; confirmation and result panels may use 16px radius. Cards are not decorative wrappers; they must group one meaningful object or state.
- **Surface:** Clear White Surface (#FFFFFF) for primary task cards; Quiet Warm Surface (#F5F4EF) for secondary groups.
- **Shadow:** Flat by default. Important cards may use a very soft shadow: `0 2px 10px rgba(31,36,35,0.08)`.
- **Borders:** 1px Measured Divider (#C7CEC9) for structure when shadow is absent.
- **Internal Padding:** 20px mobile, 24-32px tablet/desktop. High-risk summary blocks use extra vertical spacing.
- **Required Fields:** 标题、关键信息、适用对象、限制或风险、状态、主动作、详情入口。

### Navigation

- 高频入口固定位置，命名使用用户语言：预约、记录、帮助、退款、家属授权。
- 导航图标必须配文字；关键图标识别率不足时优先加文字而不是换抽象图标。
- 当前页状态用文字、颜色和形状共同表达，例如 Trust Teal 文本 + 左侧线条或底部指示。
- 移动端优先底部导航或清晰顶部返回，不隐藏返回和帮助。

### Inputs & Forms

- 标签始终在输入框上方，不使用输入前提示文案代替标签。
- 输入框最小高度 48px，边框 1px Measured Divider，focus ring 使用 Trust Teal。
- 错误文案位于字段下方，格式固定为：哪里错、为什么、怎么改、是否保留已填内容。
- 电话、日期、金额、地址、证件类字段分段校验；错误后不清空已填内容。
- 复杂表单拆成步骤，每步只问一类问题，并显示当前步骤和剩余步骤。

### Dialogs, Confirmation, and Results

- Dialog 标题必须直接说明动作和风险，例如“确认支付 299 元”而不是“温馨提示”。
- 关闭按钮和取消按钮都要可见，点击区不小于 44x44。
- R2-R4 操作提交后必须进入持久结果页，不只依赖 toast。
- 结果页包含状态、编号、时间、金额或事项、下一步、人工帮助和可分享/截图信息。

### Domain-Specific Components

- **Price Block:** 总价最醒目，明细、退款、押金、优惠和更新时间同组显示；禁止最后一步才出现附加费用。
- **Consent Block:** 授权对象、范围、期限、数据项、用途和撤回方式分区展示；默认不勾选高风险授权。
- **Help Entry:** 当前页相关帮助优先，电话/人工/家属分享至少一种低门槛方式。
- **Status Timeline:** 进行中、异常、完成状态按时间排列，异常状态必须给下一步。
- **Family Assist Banner:** 家属协作时显示操作者身份、权限范围、记录和撤回入口。

## 5. Layout Principles

### Grid & Structure

- **Max Content Width:** 1200px for task/detail pages; 1440px only for dashboard overview.
- **Form Width:** 320-640px; confirmation and result pages keep compact readable width.
- **Grid System:** 8px spacing base, 12-column desktop grid, single-column mobile layout below 768px.
- **Breakpoints:** Mobile <768px, tablet 768-1024px, desktop 1024-1440px, wide >1440px.
- **No Horizontal Scroll:** Mobile screens must reflow tables into cards or grouped lists.

### Whitespace Strategy

- 主操作周围至少 16px 留白；相邻点击目标至少 8px 间距。
- 信息卡内小组间距至少 12px；关键模块间距至少 16px；页面区块间距 32-48px。
- 首屏只放主任务、关键状态、风险、帮助入口，不把所有卖点塞进首屏。
- 高风险页面增加留白和分组，避免用户误把规则、价格、授权范围读成装饰信息。

### Alignment & Visual Balance

- 内容型页面左对齐，保证中文阅读路径稳定。
- 状态页可居中主状态，但编号、下一步、帮助入口仍按列表清楚展开。
- 图片服务理解和信任，不做无意义装饰；真实年龄、自然表情、具体环境优先。
- 同类卡片字段位置一致，便于比较；价格、时间、状态、主动作不随机换位。

### Responsive Behavior & Touch

- 375px、768px、1440px 三档都必须完成主流程。
- 主点击区不小于 44x44；长辈强化主入口不小于 48x48，关键大入口可到 60x60。
- 字号放大 150% 后按钮、金额、日期、风险说明不截断。
- 开启减少动态后，流程完整，状态仍可理解。

## 6. Design System Notes for Stitch Generation

### Language to Use

- Atmosphere: “mature, calm, trustworthy daily-service interface for capable older adults”
- Density: “balanced, low-friction information density with visible recovery paths”
- Buttons: “subtly rounded, tactile, high-contrast, one primary action only”
- Cards: “quiet white surfaces with measured dividers, used only for meaningful grouped information”
- Risk: “risk-forward confirmation layout with visible cancel, undo, help, and receipt”

### Color References

- Primary action: Trust Teal (#2F766D)
- Background: Soft Porcelain Canvas (#FAFAF7)
- Primary text: Deep Human Ink (#1F2423)
- Secondary text: Readable Slate Gray (#5E6663)
- Warning: Caution Amber (#A96012)
- Error: Direct Error Red (#B42318)
- Success: Recovery Green (#287A3E)

### Component Prompts

- “Create a new elder appointment confirmation screen with one Trust Teal primary button, visible cancellation rules, a help entry, and a persistent result state.”
- “Design a payment summary card using Deep Human Ink for the total price, Warm Attention Amber for rule reminders, and Direct Error Red only for irreversible risk.”
- “Create a family-assist authorization panel that shows the family member identity, permission scope, duration, revocation path, and action history.”
- “Build a status timeline with text labels, icons, and colors together so the state remains readable in grayscale.”

### Incremental Iteration

1. Start with the task type and risk level before choosing layout.
2. Enforce one primary action per screen.
3. Add risk, recovery, and help before adding secondary content.
4. Check 150% text scaling, 44x44 tap targets, grayscale state recognition, and visible result pages.
5. Reject any screen that uses childlike visuals, fear pressure, hidden fees, default consent, or color-only state.
