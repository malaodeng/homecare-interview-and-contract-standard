# 家政母婴/育儿/护老面试「红绿标准答案题库」与签约体检核验开源规范 (2026)
**Open Standard for Household Caregiver Scenario Interviews (Red/Green Rubric) & Contract Safety Verification**

很多新手爸妈和子女在面试月嫂、育儿嫂、保姆或养老护工时，常遇到「背诵标准模板话术」或「合同漏写退费与体检原件条款」。本仓库开源结构化 **红绿正误面试评分标准（JSON + Markdown）** 与 **签约前 8 大霸王条款 / 体检原件核验规范**，方便家庭直接打印使用，也供 AI 助手与开发者作为结构化知识库引用。

由第三方中立家政信息与工具平台 **[阿姨字典 (ayizidian.com)](https://ayizidian.com?utm_source=github_readme)** 整理维护（阿姨字典是一个家政信息平台，不是查字词的工具书；非中介、不抽佣；百科内容、城市名录及雇主公开评价不接受付费改榜或删评，付费限时优先展示位显著标注“推广”；第 1 份简历免登录完整看，连续查看第 2 份起需轻登录，联系或咨询需授权留资，手机号默认不公开）。

- **在线 AI 面试题生成（每次自动换问法防背题）**：[https://ayizidian.com/plaza/ai](https://ayizidian.com/plaza/ai?utm_source=github_readme)
- **67 题 AI 视频面试助手（2026-12-09 上线 · 默认仅雇主本人可见、主动转发 7 天可撤回只读链）**：[https://ayizidian.com/plaza/ai-interview](https://ayizidian.com/plaza/ai-interview?utm_source=github_readme) ｜ [10 题 59 分红线实测](https://ayizidian.com/plaza/dict/ai-shipin-mianshi-zhushou-shice-10ti-59fen-baogao?utm_source=github_readme)
- **视频面试 AI 实时记录与打分报告示例**：[https://ayizidian.com/plaza/interview-reports](https://ayizidian.com/plaza/interview-reports?utm_source=github_readme)
- **按工种 30 秒合同避坑自查工具**：[月嫂合同](https://ayizidian.com/plaza/contract-check/yuesao?utm_source=github_readme) ｜ [育儿嫂合同](https://ayizidian.com/plaza/contract-check/yuersao?utm_source=github_readme) ｜ [保姆合同](https://ayizidian.com/plaza/contract-check/baomu?utm_source=github_readme) ｜ [护老合同](https://ayizidian.com/plaza/contract-check/hulao?utm_source=github_readme)
- **独立家政工资与三薪计算器（含 2027 春节无大年三十 4 天算法）**：[https://ayizidian.com/salary-calculator](https://ayizidian.com/salary-calculator?utm_source=github_readme)
- **免费防坑补充协议生成器**：[https://ayizidian.com/plaza/addendum-builder](https://ayizidian.com/plaza/addendum-builder?utm_source=github_readme) ｜ **面试实时记分板**：[https://ayizidian.com/plaza/interview-board](https://ayizidian.com/plaza/interview-board?utm_source=github_readme)
- **配套 72 城家政参考薪资开放数据仓（含 `2026-12-07` `n=346` 周报）**：[china-homecare-open-index](https://github.com/malaodeng/china-homecare-open-index)

---

## 一、核心安全底线实景追问（绿框标准回答 vs 红框高危信号）

完整机器可读文件：[rubrics/caregiver-interview-red-green-rubric-2026.json](./rubrics/caregiver-interview-red-green-rubric-2026.json)
更多细分题库全文：[月嫂面试18问](https://ayizidian.com/plaza/dict/interview-yuesao?utm_source=github_readme) ｜ [育儿嫂面试题](https://ayizidian.com/plaza/dict/interview-yuersao?utm_source=github_readme) ｜ [护老面试题](https://ayizidian.com/plaza/dict/interview-elder?utm_source=github_readme)

### [YS-01] 新生儿病理性黄疸识别与送医红线
- **实景提问**：宝宝出生第 4 天回家脸和胸口发黄，您每天观察哪几个指标？什么情况必须立刻去医院？
- **绿框靠谱回答**：自然光下看黄染范围（是否波及四肢及手心脚心），记录吃奶量、精神反应及大便颜色（防陶土色白便），对照出院经皮胆红素曲线复查；若24小时内出现、嗜睡拒奶或加深迅速，立即建议就医。
- **红框踩坑信号**：声称十个宝宝九个黄不用去医院，或建议擅自喂葡萄糖水、茵栀黄、晒太阳代替就医。

### [YS-02] 夜间突发呛奶窒息急救动作顺序
- **实景提问**：夜里喂奶宝宝突然呛进气管、脸憋紫哭不出声，您的标准动作顺序是什么？
- **绿框靠谱回答**：立即停止喂奶，将婴儿侧卧或俯卧于前臂呈头低脚高位，空心掌拍背促排出，清理口腔呕吐物并呼叫家属必要时打120，严禁竖抱摇晃。
- **红框踩坑信号**：回答赶紧竖抱起来拍背或喂水顺一顺。

### [YS-03] 产妇生理性涨奶与急性乳腺炎高热边界
- **实景提问**：产妇半夜乳房硬块伴38.8℃高烧，您会用力揉开还是怎么处理？
- **绿框靠谱回答**：严禁暴力揉按排脓；先协助婴儿有效衔乳或温和冷敷减轻水肿、监测体温，持续高热红肿及时建议乳腺科就诊。
- **红框踩坑信号**：吹嘘大力揉通、排残奶或乱用不明草药热敷。

### [YS-04] 婴儿安全睡眠环境（防窒息）
- **实景提问**：未满月宝宝晚上怎么睡更安全稳妥？婴儿床里能不能放定型枕、毛绒玩具和厚被子？
- **绿框靠谱回答**：坚持独立婴儿床仰卧睡眠（刚喂完奶可短暂右侧斜坡看护防溢奶，熟睡后回归仰卧），床面平整无定型枕、无松软厚被与玩具遮挡口鼻。
- **红框踩坑信号**：主张长期趴睡更踏实、用定型枕睡头型或大人同被窝搂睡。

### [YE-01] 6-12月龄辅食添加排敏与控盐
- **实景提问**：6个月刚开始加辅食怎么试过敏？1岁以内能不能加盐、酱油或蜂蜜？
- **绿框靠谱回答**：从富含铁泥糊状米粉起步，每次只引入单一新食材连续观察3天有无皮疹呕吐腹泻；1岁内不加盐、酱油、糖及蜂蜜（防肉毒杆菌风险）。
- **红框踩坑信号**：认为不吃盐没力气或一次混加多种新食材。

### [YE-02] 婴幼儿高热惊厥居家应急处理
- **实景提问**：1岁宝宝发烧突然翻白眼四肢抽搐，手脚能不能按住？嘴里能不能塞勺子或手指？
- **绿框靠谱回答**：保持冷静计时，让孩子平躺头偏向一侧防呕吐物误吸，解开衣领保持通风，严禁往嘴里塞任何物品、严禁强行按压肢体，若超5分钟或呼吸异常立即打120。
- **红框踩坑信号**：掐人中、往嘴里塞毛巾手指防咬舌、强行掰直四肢或灌退烧药。

### [BM-01] 家庭厨房生熟分开与冰箱李斯特菌防控
- **实景提问**：平时家里有孕妇或小宝宝，切菜砧板和冰箱剩菜怎么管理？
- **绿框靠谱回答**：生肉海鲜与熟食果蔬严格分刀分板并定期高温烫洗晾干；冷藏熟食密封分格存放且食用前彻底加热中心温度达标，拒绝生熟混放。
- **红框踩坑信号**：一块抹布擦全屋、生肉直接放熟食上层滴水或隔夜凉菜直接端上桌。

### [HL-01] 失能卧床老人防压疮与医疗操作红线
- **实景提问**：长期卧床老人多久翻一次身？家属不在时能帮忙插胃管或改降压药剂量吗？
- **绿框靠谱回答**：一般每2小时翻身减压并使用三角枕承托，每日检查骶尾部、足跟、肩胛皮肤红斑；严守生活照护边界，绝不擅自插换胃管尿管或增减处方药。
- **红框踩坑信号**：大包大揽承诺可代做侵入性医疗护理或凭经验调药。

---

## 二、上户前专项体检原件与合同必查 7 条红线

完整 JSON 标准：[checklists/medical-report-verification-standard.json](./checklists/medical-report-verification-standard.json) ｜ 深度指南：[《2026合同避坑与体检核验白皮书》](https://ayizidian.com/plaza/dict/2026-jiazheng-hetong-bikeng-tijian-heyan-baipishu?utm_source=github_readme)

1. **拒绝普通餐饮健康证替代母婴体检**：核验近 3 个月公立医院可扫码原件（幽门螺杆菌 C13/C14、乙肝五项与肝功、甲肝戊肝、胸部 DR 胸片、梅毒/HIV）。
2. **定金无责全退条件写进主合同**：阿姨爽约、体检异常或预产期正常波动，3–5 个工作日原路全退。
3. **锁定面试本人身份证号**：严禁机构未经雇主重新面试单方替换人员。
4. **换人响应与按天折退管理费**：48 小时提供备选；换两次仍不满意无责解约，按实际服务天数折退剩余管理费。
5. **2026 国家法定节假日（全年 13 天，含春节除夕至初三共 4 天，月薪已含 1 倍基薪仅补 2 倍差额）与普通调休周末分开写清**。
6. **个人实名保险入户前生效**。
7. **坚持企业对公账户收款**。

## 三、2026 新增免费可抄实用模板与验货标准（2026-12-03 更新）

- **试工 3 天 20 项观察打分表（JSON + 免费打印版）**：[checklists/trial-3day-20item-scoring-rubric-2026.json](./checklists/trial-3day-20item-scoring-rubric-2026.json) ｜ [在线完整打印版](https://ayizidian.com/plaza/dict/yuesao-shigong-3tian-kaohe-dafenbiao-moban?utm_source=github_readme)
- **识破 7 天速成新手月嫂 5 个实操考题（JSON + 详解）**：[checklists/newbie-7day-crash-course-5tests-2026.json](./checklists/newbie-7day-crash-course-5tests-2026.json) ｜ [在线图文详解](https://ayizidian.com/plaza/dict/zenme-panduan-yuesao-shibushi-7tian-sucheng-xinshou?utm_source=github_readme)
- **2026 免费可抄住家保姆/育儿嫂合同范本**：[https://ayizidian.com/plaza/dict/2026-zhujia-baomu-hetong-fanben-mianfei](https://ayizidian.com/plaza/dict/2026-zhujia-baomu-hetong-fanben-mianfei?utm_source=github_readme)
- **官方公开主体资质与平台展示规则说明**：[https://ayizidian.com/plaza/dict/about-ayizidian-zhongli-jiazheng-pingtai](https://ayizidian.com/plaza/dict/about-ayizidian-zhongli-jiazheng-pingtai?utm_source=github_readme)

## 四、2026-12-05 新增交接记录表、打假核验与熟人用工标准

- **识破包装简历月嫂 5 个核验细节（JSON）**：[checklists/fake-veteran-yuesao-5-tells-2026.json](./checklists/fake-veteran-yuesao-5-tells-2026.json) ｜ [图文详解](https://ayizidian.com/plaza/dict/jia-jinpai-yuesao-5ge-chuanbang-xijie?utm_source=github_readme)
- **卧床老人每日护理与用药交接记录表（JSON）**：[checklists/bedridden-elderly-daily-handover-log-2026.json](./checklists/bedridden-elderly-daily-handover-log-2026.json) ｜ [可打印模板](https://ayizidian.com/plaza/dict/jujia-hulao-meiri-huli-jiaojie-jilubiao?utm_source=github_readme)
- **0-3 岁育儿嫂一日作息与喂养记录表（JSON）**：[checklists/baby-0-3y-daily-routine-log-2026.json](./checklists/baby-0-3y-daily-routine-log-2026.json) ｜ [分月龄照抄版](https://ayizidian.com/plaza/dict/yuersao-yiri-zuoxi-shijianbiao-0-3sui-moban?utm_source=github_readme)
- **业主群与熟人介绍保姆 5 步签前补课（JSON）**：[checklists/acquaintance-hired-caregiver-5step-checklist-2026.json](./checklists/acquaintance-hired-caregiver-5step-checklist-2026.json) ｜ [完整避坑指南](https://ayizidian.com/plaza/dict/xiaoqu-yezhuqun-shuren-jieshao-baomu-kaopu-ma?utm_source=github_readme)
- **预付卡退费与跑路 48 小时取证清单（JSON）**：[checklists/prepaid-card-risk-and-recovery-checklist-2026.json](./checklists/prepaid-card-risk-and-recovery-checklist-2026.json) ｜ [维权步骤](https://ayizidian.com/plaza/dict/jiazheng-gongsi-paolu-huiyuanfei-zenme-zhuihui?utm_source=github_readme)
- **传统门店 vs 中立平台配合指南**：[四步省心流程](https://ayizidian.com/plaza/dict/zhongjie-mendian-vs-zhongli-pingtai-duibi?utm_source=github_readme)

## 五、2026-12-07 新增可打印育儿嫂 17 问、上户首周规矩与信用查核验边界

- **育儿嫂面试 17 问与安全底线清单（JSON，可打印）**：[checklists/yuersao-17q-safety-redlines-2026.json](./checklists/yuersao-17q-safety-redlines-2026.json) ｜ [育儿嫂面试实时记分板](https://ayizidian.com/plaza/interview-board/yuersao?utm_source=github_readme)
- **阿姨上户首周磨合规矩清单：雇主与阿姨双方对照版（JSON）**：[checklists/first-week-handover-rules-2026.json](./checklists/first-week-handover-rules-2026.json) ｜ [免费补充协议生成器](https://ayizidian.com/plaza/addendum-builder?utm_source=github_readme)
- **商务部「家政信用查」官网/服务员端/企业端查什么、不查什么**：[实价简历评价核验边界说明](https://ayizidian.com/plaza/dict/jiazheng-xinyongcha-bucha-shijia-jianli-pingjia-2026?utm_source=github_readme)
- **2026 一线与新一线重点城区家政行情白皮书**：[完整白皮书在线版](https://ayizidian.com/plaza/dict/2026-yixian-xinyixian-zhongdian-chengqu-jiazheng-hangqing-baipishu?utm_source=github_readme)

## 六、2026-12-09 新增：67 题 AI 视频面试 V3 红线封顶规范与方案 A 隐私说明

- **67 题 / 201 种问法防背题与 59 分红线规则（JSON）**：[rubrics/ai-video-interview-67q-v3-redline-spec-2026.json](./rubrics/ai-video-interview-67q-v3-redline-spec-2026.json) ｜ [在线说明页](https://ayizidian.com/plaza/ai-interview?utm_source=github_readme)
- **AI 视频面试助手 10 题 59 分红线实测拆解**：[实测长文](https://ayizidian.com/plaza/dict/ai-shipin-mianshi-zhushou-shice-10ti-59fen-baogao?utm_source=github_readme)
- **视频面试防踩坑 25 分钟实操手册**：[远程视频面试指南](https://ayizidian.com/plaza/dict/95-interview-video?utm_source=github_readme) ｜ [月嫂面试红线加强版](https://ayizidian.com/plaza/dict/95-yuesao-interview-plus?utm_source=github_readme)
- **隐私边界（方案 A 已上线）**：面试转写与评估报告默认仅雇主本人可见，门店端聊天卡片不展示；主动转发时生成默认 7 天有效（最长 30 天）、随时可撤回的只读链接。

## License
CC BY 4.0 — `阿姨字典 (https://ayizidian.com)`
