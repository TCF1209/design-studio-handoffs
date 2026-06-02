# 制作一个可直接预览的单页 HTML 网站原型，用于 M3 Badminton Academy 向家长和学生展示“高级、可信赖”的羽毛球培训品牌形象；页面以白色与金色为主，使用客户提供的 logo，并用清晰的课程、训练价值、时间/费用占位信息和咨询 CTA 引导用户报名或询问体验课。

Audience: 家长和学生；家长关注安全、可信赖、课程结构和沟通透明，学生关注训练氛围、成长感和专业感。
Artifact tier: single_html

## Required Sections
- 顶部导航：左侧嵌入 m3_logo.jpg，右侧锚点导航与主要 CTA。
- Hero 首屏：高级白金视觉、羽毛球训练照片/光影背景、中文主标题、面向家长和学生的信任型副文案、两个 CTA。
- 信任与优势区：用占位/提案式文案呈现系统训练、小班关注、阶段进步、家校沟通等价值点，避免写成已验证事实。
- 课程项目区：儿童/青少年基础班、进阶训练班、学生竞技提升班等建议课程卡片，均标注为“建议课程/示例”。
- 训练路径区：从基础动作、步伐、击球稳定性、战术意识到比赛准备的阶段式展示。
- 时间与地点信息区：使用“待确认/占位”标签，不虚构真实地址、真实课表或教练名单。
- 价格/报名区：使用“费用待确认”或“请咨询”占位，不提供真实价格。
- 照片展示区：使用客户 logo 与临时 Pexels 原型参考图；每张 stock/reference 照片需可见标注 Prototype reference photo 和摄影/来源信用。
- FAQ 区：面向家长和学生的常见问题，可折叠展开。
- 底部 CTA 与页脚：再次引导咨询体验课；联系方式全部用占位符，除非客户后续提供真实信息。

## Interaction Requirements
- 单文件 HTML，内联 CSS 与少量内联 JavaScript。
- 导航锚点平滑滚动；移动端导航保持简洁可用。
- FAQ 使用本地前端展开/收起状态，不接入后端。
- CTA 按钮仅作为原型交互，可跳转到页面内咨询区或显示本地提示，不实现真实预约、付款或提交。
- 可加入轻微高级动效：首屏淡入、卡片 hover、滚动时轻微浮现；避免复杂动画和过度炫技。
- 响应式优先级为桌面与移动端均衡；移动端首屏、CTA、FAQ、课程卡片必须不重叠、不裁切。
- 内容密度保持 balanced：信息足够说服家长，但留白充足，体现 premium/trustworthy。
- 不使用 npm、构建步骤、后端、外部密钥、真实支付、真实预约系统或生产部署声明。

## Customer Brand
Business name: M3 Badminton Academy
Business type: badminton academy / badminton club
Brand source: provided
Allow DuoCode/Studio branding: no
- Palette: White base (#FFFFFF)
- Palette: Refined gold accent (#D6A83A)
- Palette: Ink navy text (#172033)
- Palette: Warm ivory highlight (#FFF8E6)
- Style: premium
- Style: trustworthy
- Style: clean modern
- Style: parent-friendly
- Style: student-focused
- Style: sports academy
- Note: 客户提供俱乐部名称：M3 Badminton Academy。
- Note: 客户提供 logo 文件 m3_logo.jpg；设计需基于 logo 的白色 + 金色方向。
- Note: 可见网站文案建议使用中文，因为客户当前沟通为中文；若后续客户要求英文或双语，再调整。
- Note: 内容由设计系统先行拟定，但所有未由客户提供的业务事实必须以“建议/占位/待确认”方式呈现。

## Customer Artifact Brand Constraints
- 必须使用客户品牌 M3 Badminton Academy，不得使用 DuoCode/Design Studio 的名称、logo、颜色或视觉身份作为该网站品牌。
- 主视觉以白色为底、金色为强调色，整体感觉高级、干净、可信赖。
- logo 优先放置在 header 与 hero 区域；如图片尺寸不适配，应保持比例，不拉伸变形。
- 避免过暗、过电竞、过儿童化或廉价促销感的视觉表达。
- 不得把 stock/reference 图片中的人物、场地、教练或学生描述为 M3 Badminton Academy 的真实成员或真实设施。

## Forbidden Claims
- 不要声称 M3 Badminton Academy 有真实认证教练、获奖记录、固定地址、真实课表、真实价格、真实学生人数、真实升学/比赛成绩或真实客户评价，除非客户后续以文字明确提供。
- 不要把 Pexels/stock/reference 图片中的人物、场地或活动说成 M3 Badminton Academy 的真实教练、真实学生、真实设施或真实赛事。
- 不要实现或暗示真实在线付款、真实预约提交、真实 CRM/WhatsApp/邮件集成、真实后台管理或生产部署。
- 不要承诺训练效果、比赛成绩、升学结果或 guaranteed improvement。
- 不要在客户网站中使用 DuoCode 或 Design Studio 品牌作为页面视觉身份或对外文案。