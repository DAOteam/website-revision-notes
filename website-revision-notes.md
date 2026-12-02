# 新站修改意见

## 117｜修正首页仍显示旧内容的视频时长FAQ

**状态：待修改。适用范围：正式站首页“How long are the generated videos?”问答及对应FAQPage结构化数据，桌面端及移动端。**

- 截图中仍显示旧答案，将所有图生视频统一描述为5秒。删除整段旧答案，保留问题 **How long are the generated videos?**。
- 新答案：**Free videos are 5 seconds long. With Premium Tools, you can generate individual videos up to 15 seconds long. For longer films with no limit on total length, use AI Movie to create connected clips and export them as one video.**
- 明确只有免费工具的视频固定5秒；Premium Tools单个视频最长15秒；AI Movie通过连续生成相互衔接的Clip并导出影片，实现总时长不限，不暗示单次生成无限长或AI Movie免费。
- 答案中的 **Premium Tools** 链接至 **/image-to-video/**，**AI Movie** 链接至 **/ai-movie/**。
- 同步修改首页 **FAQPage JSON-LD** 中该问题的acceptedAnswer，保持可见答案与结构化数据一致。
- 验收以正式域名 **https://vidou.ai/** 为准：部署后检查桌面端、移动端、页面源码及缓存更新，确保不再出现旧的整段5秒答案，两个功能链接可用；其他FAQ、Title、H1及URL保持原样。

## 118｜为AI Movie增加页面分步引导及可重复打开的入口

**状态：待修改。适用范围：/ai-movie/的电影列表、创建弹窗、Clip编辑及完整电影播放/导出页面，覆盖桌面端和移动端。**

- 改为直接在真实页面上提供交互式新用户引导：高亮当前操作区域，在其附近展示简短说明和步骤进度，帮助用户理解“创建电影 → 添加参考图 → 描述Clip → Preview → 续接Clip → HD → 导出”的流程。
- 首次进入AI Movie时展示简短欢迎提示，提供 **Show me how** 和 **Skip**；用户主动开始后再展开引导。记录已完成或已跳过状态，不在每次访问时重复自动弹出。
- 保留固定的 **Quick tour** 入口：电影列表页放在 **Create movie** 附近，电影编辑页右上角菜单中也提供同名入口，随时可以重新打开。现有描述框旁的 **Guide** 继续负责描述写法，保持其内容与用途，不将两个入口混为一谈。

### 引导步骤与英文文案

| 步骤 | 高亮区域 | 标题 | 说明 |
| --- | --- | --- | --- |
| 1 | Create movie及创建弹窗 | Create your movie | Give your movie a name, then choose its aspect ratio and HD resolution. |
| 2 | Reference Images中的上传与命名区域 | Add your characters | Upload a clear picture for each character and give them a name. Use the same references throughout your movie. |
| 3 | 描述框上方的角色名称及描述框 | Describe your first clip | Click a character’s name to insert their reference, then describe what happens in this clip. |
| 4 | Duration及Preview Clip按钮 | Preview first | Choose a duration that fits the action. Check the credit cost, then generate a preview to review the result. |
| 5 | Add Clip及现有确认弹窗 | Continue your story | Add the next clip to continue from the previous one. Once the next preview is generated, earlier previews can no longer be edited or regenerated. |
| 6 | 单Clip的Generate HD及完整电影页的批量HD入口 | Generate in HD | Happy with your previews? Generate HD for one clip, or render the remaining clips from the full-movie page. |
| 7 | Play all & export、HD切换及导出/下载按钮 | Export your movie | Select Play all & export, choose HD, and export your clips as one video. Download it when it’s ready. |

### 推进、退出与恢复规则

- 引导跟随实际页面状态推进：创建成功后定位参考图，图片上传成功并命名后定位描述框；添加下一段后在新Clip上说明连续生成的流程。真实操作尚未完成时，不误报该步骤已完成。
- 提供 **Back / Next / Skip tour** 和关闭按钮，用户可先浏览后续说明，不强制上传素材、发起任务或花费积分才能看完引导。引导本身不自动创建电影、填写/替换描述、上传图片、点击生成或扣除积分。
- 生成Preview、HD及导出等待期间收起遮挡页面的引导层，保留正常进度和操作；成功后在用户回到相应页面时提示下一步。任务失败或积分不足时保留正常错误处理，不误推进到成功步骤。
- **Add Clip** 的锁定规则必须清楚说明，并保留现有添加Clip确认弹窗及“以后不再提示”的独立设置；引导不能绕过该确认，也不改变锁定规则。
- 从已有Movie中重新打开引导时，根据当前页面及Clip状态定位可用区域；目标控件尚不存在时，先说明如何进入对应页面，不将提示定位到空白处，不擅自切换或修改用户的创作内容。
- 任意时刻退出或重新开启引导，均保留当前图片、描述、参数、选中Clip及已有结果。跳过、关闭及引导完成状态与作品数据分离。

### 移动端与验收

- 桌面端提示卡贴近高亮目标，移动端使用紧凑底部提示卡并将目标滚动到可见区域；卡片不遮挡当前需点击的控件。高亮区域允许完成当前操作，其他区域的遮罩不会导致页面无法退出或操作。
- 支持键盘操作、清晰焦点、Escape退出及步骤变化提示；目标控件切换、弹窗打开、滚动或屏幕尺寸变化后重新定位，避免高亮错位、超出屏幕或遗留遮罩。
- 验收：新用户可开始或跳过；创建、上传命名、引用角色、设置时长、Preview、添加下一段、HD、导出均可按引导完成；可以不消费积分浏览教程；处理中/失败/积分不足时不误推进；老用户可从两个Quick tour入口重开，关闭后数据不丢失；桌面端、移动端均无按钮遮挡、弹窗层级冲突或锁死。

## 119｜价格卡片增加折扣标签

**状态：待修改。适用范围：Pricing套餐卡片，桌面端及移动端。**

- **Pro** 卡片在卡片内部右上角增加 **60% OFF** 小胶囊标签，位置与截图中Max现有70%折扣标签一致；Pro顶部边框中央已有的绿色 **MOST POPULAR** 标签保留。两个标签分别位于顶部中央和内部右上角，不叠放、不相互遮挡。
- **Max** 的 **70% OFF** 保留现有卡片内部右上角的位置。Pro和Max折扣标签使用相同高度、尺寸、内边距及距卡片上边和右边的间距，统一改为 **红色背景＋白色文字**，建议背景 **#DC2626**、文字 **#FFFFFF**，使用实色背景，不再沿用深红底红字或橙金色样式。不将折扣放在价格旁或套餐名与价格之间，套餐名、价格和单价继续居中且横向对齐，不因新增标签增加卡片高度。
- 以 **Basic的每积分单价** 为比较基准，按套餐实际金额与积分数量计算节省比例：`1 - (套餐价格 / 套餐积分) / (Basic价格 / Basic积分)`。不可直接比较不同积分数量的套餐总价，也不可使用已经舍入的展示单价计算。
- 按当前套餐计算：Basic **$15.99 / 300 credits**；Pro **$29.99 / 1500 credits**，节省约 **62.49%**，优惠比例保守取整，标签仅显示 **60% OFF**。页面不显示 **vs. Basic per credit** 或其他比较基准小字；计算基准仅用于折扣计算。
- 同步统一Max现有的折扣标签样式与计算基准：当前 **$69.99 / 5000 credits**，节省约 **73.74%**，按用户确认保留 **70% OFF**；将当前 **Basic -70%** 统一为上述标签文案与样式。Basic不显示折扣标签。标签优惠比例按实际节省比例向下取到10个百分点的整数档位，不夸大优惠。
- 标签应根据实际套餐数据计算，套餐价格或积分变化时同步更新。此次不调整售价、积分数量或付款规则；不增加虚构的划线原价、倒计时或限时优惠描述。
- 相关每积分单价展示使用实际金额除以积分数量并按统一精度四舍五入；当前Pro三位小数应显示 **$0.020 / Credit**，避免继续显示与实际不符的 **$0.019 / Credit**。
- 验收：Pro内部右上角显示 **60% OFF**、顶部边框中央显示 **MOST POPULAR**，Max内部右上角显示 **70% OFF**；两张卡片折扣标签位置和样式一致，无额外比较基准小字。桌面端、移动端及窄屏下，标签均不与套餐名称、热门标签或卡片圆角边框重叠，保持足够间距；总价、单价及购买按钮清晰可见，支付流程正常。

## 120｜修正站点地图的页面最后更新时间

**状态：待修改。适用范围：正式站 https://vidou.ai/sitemap.xml 的lastmod字段及其生成逻辑。**

- 核对各页面最近一次实质内容更新记录，将 **lastmod** 修正为准确日期。审查时首页仍为 **2026-10-01**，Pricing仍为 **2026-09-05**；优先核对近期已调整的定价、首页FAQ和相关功能说明，不能在内容更新后继续沿用过期的固定日期。
- 正确日期以CMS内容更新时间、可追溯的内容提交记录及对应更新实际对外生效记录为依据；源码提交尚未上线时，不提前将其作为线上页面更新时间。不得凭猜测填日期，不统一将全部页面改成今天，也不使用每次部署时间或构建产物文件时间代替内容更新时间。
- 页面主要正文、价格、重要链接或结构化数据发生实质变化并上线时，才更新对应URL的lastmod；仅重新部署、版权年份、用户登录状态、积分余额或任务进度变化时，不更新该字段。历史未变更页面保留其准确日期。
- 各语言页面按其自身内容更新记录维护；如共用定价等内容确实同时更新，可同步使用该次实际更新日期，不盲目批量刷新所有语言和所有页面。
- lastmod输出有效的 **YYYY-MM-DD** 日期或带时区的标准日期时间，不出现未来日期；无法可靠追溯的页面先省略可选的lastmod字段，避免保留明知失真或新编造的日期。
- 将日期维护纳入内容发布/站点地图生成流程，避免后续内容更新时再次遗漏。此次保持现有URL、canonical和hreflang映射不变，不因修正日期删除现有页面或调整其路径。
- 部署后刷新相关缓存，检查公开sitemap返回200且XML可解析；将修改的每个URL及新旧lastmod与实际更新记录逐一核对。连续请求、无内容变更重新部署时日期应保持稳定；页面再次实质更新上线后，只有对应日期发生变化。
