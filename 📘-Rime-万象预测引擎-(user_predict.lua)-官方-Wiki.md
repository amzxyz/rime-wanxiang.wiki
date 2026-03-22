# user_predict.lua：Rime 智能联想与语境记忆引擎

`user_predict.lua` 是一款专为 Rime 架构设计的**全生命周期语境大脑**插件。它跳出了传统输入法“死板查词”的局限，通过极具创新的 **双引擎驱动模式**，全方位接管并优化你的本地输入体验。

---

## 🌟 一、 核心大功能：双引擎驱动模型 (Dual-Engine)

本插件最强大的地方在于，它将语境预测拆分成了两个独立且互补的子系统。你可以自由决定开启哪一个，或将两者结合使用。

### 1. 引擎 A：上屏后联想预测 (Post-Predict)
**定位**：主动预测未来（由 `Translator` 模块负责）。
* **行为**：当你把一个词上屏后，输入框清空，引擎会根据历史语境，**凭空生成**并推荐你最可能输入的下一个词（伴随 `›` 占位符）。
* **爽点**：实现“一路狂按空格，直接蹦出一长串句子”的极速连打体验。

### 2. 引擎 B：输入中上下文调频 (Context Reorder)
**定位**：暗中辅助当下（由 `Filter` 模块负责）。
* **行为**：在你敲击拼音/笔画时，引擎会实时扫描当前候选词。如果发现某个词正好完美契合你**刚刚上屏的语境**，它会瞬间把这个词**强行提权到第一位**。
* **爽点**：实现**“无感训练”**。无需刻意盯联想框，只要按肌肉记忆打字，系统就会暗中帮你把最对味的词排在首位，越用越准。

### 3. 底层算法：瀑布流匹配与时间衰减
* **瀑布流降级查询**：先查 S-Gram（特权直达），再查 2-Gram（精准双上文，权重提权 10000 倍），查不到退回 1-Gram（核心单上文，权重提权 100 倍），最后用 P-Gram（长句碎化后缀，权重基础值）做模糊接话兜底。
* **动态遗忘公式**：
  $$Score = Count \times DecayRate^{\frac{AgeInSeconds}{86400}}$$
  引入时间惩罚，一年前打过 100 次的旧词，会迅速被最近打过 5 次的新词顶替，让词库永远保持“当下最新鲜”的状态。

---

## 🛠️ 二、 极简安装与 YAML 配置指南

只需三步，即可将这台引擎完美嵌入你的 Rime 方案中。

### 第一步：注册 Lua 脚本
将 `user_predict.lua` 放入 `rime/lua/` 目录下。然后在你的 `rime.lua` 文件中添加以下注册代码：
```lua
local user_predict = require("user_predict")
user_predict_processor = user_predict.P
user_predict_translator = user_predict.T
user_predict_filter = user_predict.F
第二步：挂载引擎与快捷开关
打开你的方案文件（如 xxx.schema.yaml 或 custom.yaml），在 switches 中添加总开关，并在 engine 中按正确顺序挂载三剑客：

YAML
switches:
  - name: prediction
    states: [ 联想关, 联想开 ]
    reset: 1  # 1 为默认开启联想，0 为默认关闭

engine:
  processors:
    - lua_processor@user_predict_processor   # ⚠️ 必须放在靠前位置（如 key_binder 前面），以确保精准拦截按键
    # ... 其他 processors ...
  translators:
    # ... 其他 translators ...
    - lua_translator@user_predict_translator # 负责生成上屏后的预测候选词
  filters:
    # ... 其他 filters ...
    - lua_filter@user_predict_filter         # ⚠️ 建议放在靠后位置，负责最终的候选词实时提权调频
第三步：自定义个性化参数 (可选)
在方案文件的根节点（与 engine 同级）添加 user_predict 配置树，你可以根据个人手感精细微调：

```YAML
user_predict:
  enable_post_predict: true      # 引擎 A：是否开启上屏后的联想预测
  enable_context_reorder: true   # 引擎 B：是否开启输入过程中的实时上下文调频
  max_candidates: 5              # 候选栏中最多显示的联想词数量
  max_predictions: 3             # 级联深度：允许连续自动预测的最大跳数
  expiry_days: 90                # 物理生命周期：超 90 天未使用的记录将被销毁
  activation_days: 7             # 激活锁：新词若 7 天内不再使用，将被视为噪音冷冻
  decay_rate: 0.85               # 遗忘衰减率：数值越小，旧词权重掉得越快
  context_timeout: 5000          # 语境熔断 (ms)：停顿超 5 秒自动切断上下文，防远距离穿透
  enable_predict_space: false    # 键盘双模式 AB 面开关（详见下文第四节）
```
🛡️ 三、 数据库防线与自洁机制 (Data Defense)
1. 数据洁癖：只收录最有价值的中文
铁血纯汉字白名单：上屏词只要混入一个英文字母、数字或残余拼音，直接物理切断记忆链，绝对不写入数据库，彻底杜绝脏数据。

高频句末字特许：特许 吗、呢、吧、了、的、啥 等 30+ 个日常高频句尾字与标点（！？，。）建立联系。但标点一旦上屏，即刻触发安全熔断，切断上下文，防止标点跨句污染。

ABA 防折返拦截：自动拦截类似 你好 -> 你好 的重复动作，阻止无效数据入库，同时完美保留历史语境链条不中断。

2. 数据自洁与多端同步
静默垃圾回收 (GC)：系统每 24 小时进行一次扫描。自动清理过期未转正的 P 碎片与陈旧记录。

LWW 智能同步：输入 /outpredict 导出本地库；输入 /inpredict 导入。采用 Last Write Wins 策略对比时间戳，智能覆盖旧数据，完美支持跨设备无损合并。

⌨️ 四、 交互细节打磨 (UX & Refinements)
1. 独创“双模式”按键反转 (enable_predict_space)
为了平衡“畅快选词”与“精准输入空格”的冲突，你可以通过 YAML 自由决定键盘形态：

模式 B (默认 false，沉浸预测流)：Space 空格键交由 Rime 原生系统顺滑选词；按下 Tab、→ 或 \ 等替身键时，打断联想并强制输出一个物理空格。

模式 A (true，精准空格流)：Space 强制打断联想并输出物理空格；替身键仅作纯粹的打断清空。

💡 核心快捷键说明：
无论处于哪种模式，按 Enter 回车键 时，不仅会吃掉预测框，还会直接穿透到底层执行消息发送或换行，实现打字心流 0 顿挫；按 Esc 键 永远只做纯粹的拦截打断。

2. 多级事务回滚 (Undo 机制)
手滑选错了词？在 5秒内 连按 Backspace 退格键，系统不仅会删去屏幕上的错字，还会潜入 LevelDB 数据库撤销刚刚为你增加的词频权重。
(自带底层安全锁：仅在联想状态或完全空框时生效，正常打拼音输错退格时绝不触发，彻底防止词库误删。)

3. 移动端“乱码终结者”与物理抹杀
防退格乱码：针对手机端（同文/iRime）退格键常导致虚拟占位符产生残影的痛点，实施前置清空 + 后置对齐的双层劫持，按退格瞬间彻底干净。

物理级抹杀：遇到死活不想看到的垃圾候选词？选中它并按下 Ctrl + Del 或 Shift + Del，将其从数据库各个多维关联中彻底物理销毁。