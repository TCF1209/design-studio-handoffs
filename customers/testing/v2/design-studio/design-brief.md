# Build a shippable single-file HTML prototype for M3 Badminton Academy: a premium, bright, modern-athletic Chinese website for parents, youth players, and adult beginners, using the provided logo and founder image, with slight animations and balanced responsive behavior across desktop and mobile.

Audience: 家长、青少年羽毛球学员、成人初学者，以及想了解 M3 Badminton Academy 课程、教练、价格和报名方式的潜在客户。
Artifact tier: single_html

## Required Sections
- 首页 Hero：中文主标题、副标题、核心卖点、报名 CTA、课程咨询 CTA，视觉上高级、有运动张力
- 品牌信任条 / 数据亮点：使用明确 placeholder，例如「示例：200+ 学员」「示例：每周 20+ 训练时段」
- Founder 介绍 section：使用 founder_m3.jpg；中文文案可生成但要标注为示例/placeholder，避免把未提供的资历当真实事实
- 课程介绍：青少年基础班、进阶训练班、成人初学班、私教/小组训练等，可使用示例课程结构
- 教练介绍：可生成 2-3 位示例教练卡片，但姓名、资历、认证、经历必须是 placeholder 或示例内容
- 每周课程时间表：用中文表格展示周一至周日示例时段，适配手机
- 价格配套：用示例套餐，如体验课、月度小组课、进阶训练、私教课；价格必须标注为示例价格/待确认
- 学生成果：展示示例成果与训练成长路径，不要声明真实比赛成绩；可写「示例成果」
- FAQ：中文常见问题，覆盖适合年龄、是否零基础、装备、试课、付款、请假补课等
- 报名 CTA：页面底部强 CTA，表单为静态原型或前端模拟，不提交真实数据
- 页脚：logo、导航、示例地址/联系方式标注为 placeholder，可含社交媒体占位

## Interaction Requirements
- 单页锚点导航：点击导航滚动到 Hero、课程、Founder、教练、时间表、价格、成果、FAQ、报名
- 轻微动效：首屏元素淡入、卡片 hover 提升、CTA hover 状态、section 进入视口时轻量 reveal；避免过度动画影响高级感
- 响应式平衡：桌面端有宽屏高级排版，移动端保持 CTA 易点击、时间表可横向滚动或转换为卡片
- FAQ 手风琴交互：点击展开/收起答案
- 报名表单静态模拟：姓名、年龄/水平、目标课程、联系方式；提交后显示「已收到报名意向（原型示例）」提示，不要连接后端
- 价格卡片交互：推荐套餐视觉突出，hover 轻微高亮
- 时间表可读性：桌面表格、移动端卡片或可滚动表格，避免文字挤压
- 所有外部链接、电话、地址、社媒均使用 placeholder 或 #，除非客户之后提供真实资料

## Customer Brand
Business name: M3 Badminton Academy
Business type: Badminton academy
Brand source: proposed
Allow DuoCode/Studio branding: no
- Palette: Proposed: #FFFFFF 作为主背景，营造明亮高级感
- Palette: Proposed: #0B0D10 深黑色用于标题、导航、按钮和高级对比
- Palette: Proposed: #F5F6F2 暖白/浅灰作为分区背景
- Palette: Proposed: #D6B25E 香槟金作为高级点缀、徽章、分割线
- Palette: Proposed: #2DD4BF 或 #16A085 少量运动感青绿色用于速度线、hover 或课程标签
- Palette: Proposed: #E8ECEF 冷灰用于边框、表格和卡片层次
- Style: 中文文案
- Style: 高级
- Style: 明亮
- Style: 白色为主
- Style: 黑色点缀
- Style: 现代运动感
- Style: 可信赖
- Style: 不普通模板化
- Style: 轻微动效
- Style: 响应式平衡
- Style: 干净留白
- Style: 强烈但克制的运动线条
- Note: 客户提供 m3_logo.jpg，应作为 M3 Badminton Academy 的品牌 logo 使用或参考。
- Note: 客户提供 founder_m3.jpg，应放入 Founder 介绍 section。
- Note: 客户允许地址、团队、价格、成果、评价等内容自行生成；生成时必须用「示例」「待确认」「placeholder」等方式避免伪装为真实资料。
- Note: 网站文案必须使用中文。
- Note: 不要使用 DuoCode/Design Studio 的品牌、颜色、logo、公司名或产品文案。

## Customer Artifact Brand Constraints
- 客户 artifact 必须以 M3 Badminton Academy 为品牌主体。
- 整体视觉以白色为主，黑色作为高级对比，辅以少量高级点缀色。
- 不要做成常见健身房模板或普通教育机构模板；需要有定制感、运动速度感和可信赖气质。
- 使用现代运动感字体气质：中文建议系统字体栈优先，例如 PingFang SC、Microsoft YaHei、Noto Sans SC；英文/数字可搭配 Inter/Arial fallback。
- 所有真实业务事实未提供时必须标注为示例或待确认，尤其是 founder 姓名履历、教练资历、价格、地址、学生成绩、评价。
- 不得在客户网站里出现 Studio/DuoCode 品牌元素或服务声明。
- 使用客户上传图片时不得从图片内容推断未在文字中提供的真实身份、奖项、地点、证书或商业承诺。

## Forbidden Claims
- Do not state real founder name, biography, certifications, tournament history, coaching years, or achievements unless the customer provides them in text; if used, label as 示例 / 待确认.
- Do not state real coach names, credentials, certifications, national-team history, awards, or experience unless provided by customer; use placeholder coach profiles only.
- Do not claim verified student outcomes, competition wins, school team admissions, ranking improvements, or guaranteed skill improvement; use 示例成果 only.
- Do not present prices as final or official; all generated prices must be labeled 示例价格 / 待确认.
- Do not present address, phone number, WhatsApp, email, social media, or business hours as real unless provided later; use placeholder labels.
- Do not claim safety, legal compliance, insurance coverage, child protection policy, certification, or professional accreditation without customer-provided evidence.
- Do not claim the registration form sends real enquiries or processes payment; it is a prototype interaction only.
- Do not use DuoCode/Design Studio branding, company name, logo, colors, or service claims inside the M3 Badminton Academy website.