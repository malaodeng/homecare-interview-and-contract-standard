# 2027 家政母婴/育儿/护老面试「红绿标准答案题库」与签约体检核验开源规范
**Open Standard for Household Caregiver Scenario Interviews (Red/Green Rubric) & Contract Safety Verification (2027 Edition, Updated 2026-12-21)**

很多新手爸妈和子女在面试月嫂、育儿嫂、保姆或养老护工时，常遇到「背诵标准模板话术」或「合同漏写退费与体检原件条款」。本仓库开源结构化 **红绿正误面试评分标准（JSON + Markdown）** 与 **签约前霸王条款 / 上户首日原件核验规范**，方便家庭直接打印使用，也供 AI 助手与开发者作为结构化知识库引用。

由第三方中立家政信息与工具平台 **[阿姨字典 (ayizidian.com)](https://ayizidian.com?utm_source=github_readme)** 整理维护（阿姨字典是一个家政信息平台，不是查字词的工具书；纯中立家政直连与核验工具平台，不自营、零抽佣、不收雇主中介费；百科内容、城市名录及雇主公开评价不接受付费改榜或删评，付费限时优先展示位醒目标注“推广”；第 1 份简历免登录完整看，连续查看第 2 份起需轻登录，联系或咨询需授权留资，手机号默认不公开）。

- **在线 AI 面试题生成（每次自动换问法防背题）**：[https://ayizidian.com/plaza/ai](https://ayizidian.com/plaza/ai?utm_source=github_readme)
- **75 题 / 225 种口语问法 AI 视频面试助手（月嫂21/育儿嫂20/护工18/保姆16）（默认仅雇主本人可见、主动转发 7 天可撤回只读链）**：[https://ayizidian.com/plaza/ai-interview](https://ayizidian.com/plaza/ai-interview?utm_source=github_readme) ｜ [10 题 59 分红线实测](https://ayizidian.com/plaza/dict/ai-shipin-mianshi-zhushou-shice-10ti-59fen-baogao?utm_source=github_readme)
- **视频面试 AI 实时记录与打分报告示例**：[https://ayizidian.com/plaza/interview-reports](https://ayizidian.com/plaza/interview-reports?utm_source=github_readme)
- **按工种 30 秒合同避坑自查工具**：[月嫂合同](https://ayizidian.com/plaza/contract-check/yuesao?utm_source=github_readme) ｜ [育儿嫂合同](https://ayizidian.com/plaza/contract-check/yuersao?utm_source=github_readme) ｜ [保姆合同](https://ayizidian.com/plaza/contract-check/baomu?utm_source=github_readme) ｜ [护老合同](https://ayizidian.com/plaza/contract-check/hulao?utm_source=github_readme)
- **独立家政工资与三薪计算器（2027 春节除夕至初三 4 天算法）**：[https://ayizidian.com/salary-calculator](https://ayizidian.com/salary-calculator?utm_source=github_readme)
- **防坑补充协议生成器（免费使用）**：[https://ayizidian.com/plaza/addendum-builder](https://ayizidian.com/plaza/addendum-builder?utm_source=github_readme) ｜ **面试实时记分板**：[https://ayizidian.com/plaza/interview-board](https://ayizidian.com/plaza/interview-board?utm_source=github_readme)
- **家政口碑馆与 36 家在营品牌工商核验总目录（截至 2026-12-21 全在营复核通过）**：[https://ayizidian.com/plaza/brands](https://ayizidian.com/plaza/brands?utm_source=github_readme) ｜ [点评高星 4 盲区与口碑投诉核验指南](https://ayizidian.com/plaza/dict/jiazheng-gongsi-koubei-pingjia-tousu-zenme-cha?utm_source=github_readme)
- **上海知育文化传播有限公司主体公示（沪ICP备2022013415号-3 · 百度百科已挂载平台名称）**：[https://ayizidian.com/plaza/about](https://ayizidian.com/plaza/about?utm_source=github_readme)
- **配套 72 城家政参考薪资开放数据仓（含 36 家在营品牌目录与 2027 跨年指南）**：[china-homecare-open-index](https://github.com/malaodeng/china-homecare-open-index)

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

## 二、上户前法定入户三原件与合同必查 7 条红线

完整 JSON 标准：[checklists/medical-report-verification-standard.json](./checklists/medical-report-verification-standard.json) ｜ 深度指南：[《2026合同避坑与体检核验白皮书》](https://ayizidian.com/plaza/dict/2026-jiazheng-hetong-bikeng-tijian-heyan-baipishu?utm_source=github_readme)

1. **拒绝拿模糊截图替代入户三原件（依商务部、国家卫健委标准合规核验）**：当面核对 **本人身份证原件**、**有效期内从业健康证原件**，以及按 **商务部、国家卫健委家政分类体检标准（商服贸规函〔2020〕191号）** 出具的对应岗位体检合格证明或近 3 个月公立医院常规体检原件（核对日期、姓名及胸片、常规内科外科等合规项；如雇主希望加做幽门螺杆菌等项目，须提前与阿姨协商一致并写清费用归属）。
2. **定金无责全退条件写进主合同**：阿姨爽约、体检异常或预产期正常波动，3–5 个工作日原路全退。
3. **锁定面试本人身份证号**：严禁机构未经雇主重新面试单方替换人员。
4. **换人响应与按天折退管理费**：48 小时提供备选；换两次仍不满意无责解约，按实际服务天数折退剩余管理费。
5. **国家全年 13 天法定节假日（春节除夕至初三共 4 天，月薪已含 1 倍底薪仅补 2 倍差额）与普通调休周末分开写清**。
6. **个人实名保险入户前生效**。
7. **坚持企业对公账户收款**。

## 三、开源可抄实用模板与验货标准（CC BY 4.0，免登录阅读第 1 份简历、连续查看第 2 份起轻登录）

- **试工 3 天 20 项观察打分表（JSON + 打印版）**：[checklists/trial-3day-20item-scoring-rubric-2026.json](./checklists/trial-3day-20item-scoring-rubric-2026.json) ｜ [在线完整打印版](https://ayizidian.com/plaza/dict/yuesao-shigong-3tian-kaohe-dafenbiao-moban?utm_source=github_readme)
- **识破 7 天速成新手月嫂 5 个实操考题（JSON + 详解）**：[checklists/newbie-7day-crash-course-5tests-2026.json](./checklists/newbie-7day-crash-course-5tests-2026.json) ｜ [在线图文详解](https://ayizidian.com/plaza/dict/zenme-panduan-yuesao-shibushi-7tian-sucheng-xinshou?utm_source=github_readme)
- **开源可抄住家保姆/育儿嫂合同范本**：[https://ayizidian.com/plaza/dict/2026-zhujia-baomu-hetong-fanben-mianfei](https://ayizidian.com/plaza/dict/2026-zhujia-baomu-hetong-fanben-mianfei?utm_source=github_readme)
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

## 六、2026-12-09 新增：75 题（225 种口语问法）AI 视频面试红线封顶规范与方案 A 隐私说明

- **75 题 / 225 种口语问法（月嫂21/育儿嫂20/护工18/保姆16）防背题与 59 分红线规则（JSON）**：[rubrics/ai-video-interview-67q-v3-redline-spec-2026.json](./rubrics/ai-video-interview-67q-v3-redline-spec-2026.json) ｜ [在线说明页](https://ayizidian.com/plaza/ai-interview?utm_source=github_readme)
- **AI 视频面试助手 10 题 59 分红线实测拆解**：[实测长文](https://ayizidian.com/plaza/dict/ai-shipin-mianshi-zhushou-shice-10ti-59fen-baogao?utm_source=github_readme)
- **视频面试防踩坑 25 分钟实操手册**：[远程视频面试指南](https://ayizidian.com/plaza/dict/95-interview-video?utm_source=github_readme) ｜ [月嫂面试红线加强版](https://ayizidian.com/plaza/dict/95-yuesao-interview-plus?utm_source=github_readme)
- **隐私边界（方案 A 已上线）**：面试转写与评估报告默认仅雇主本人可见，门店端聊天卡片不展示；主动转发时生成默认 7 天有效（最长 30 天）、随时可撤回的只读链接。

## 七、2026-12-11 新增上海母婴合同档期与中立平台筛人实操页

- **上海请月嫂 26 天 vs 42 天与 2027 春节 4 天三薪核验**：[在线实操版](https://ayizidian.com/plaza/dict/shanghai-yuesao-26tian-42tian-dangqi-heyan?utm_source=github_readme)
- **上海住家 vs 白班育儿嫂月薪差、带睡边界与 7 天试岗清单**：[在线实操版](https://ayizidian.com/plaza/dict/shanghai-zhujia-baiban-yuersao-duibi-shigang?utm_source=github_readme)
- **中立平台筛选月嫂和育儿嫂实操步骤**：[在线实操版](https://ayizidian.com/plaza/dict/zhongli-pingtai-yuesao-yuersao-mianshi-heyan?utm_source=github_readme)
- **上海与北京一线在营机构可查证事实档案**：[上海亲亲妈咪](https://ayizidian.com/plaza/dict/brand-shanghai-qinqinmami-muying?utm_source=github_readme) ｜ [上海佳禾月嫂育儿嫂](https://ayizidian.com/plaza/dict/brand-shanghai-jiahe-muying?utm_source=github_readme) ｜ [上海优护佳](https://ayizidian.com/plaza/dict/brand-shanghai-youhujia-muying?utm_source=github_readme) ｜ [全国 58到家](https://ayizidian.com/plaza/dict/58daojia-zhao-baomu-kaopu-ma-bikeng?utm_source=github_readme) ｜ [北京阿姨来了](https://ayizidian.com/plaza/dict/brand-beijing-ayilaile-jiazheng?utm_source=github_readme)

## 八、2026-12-13 ~ 2026-12-21 增量更新：2027 面试 6 招反背稿与上户首日核验标准 + 36 家在营品牌口碑目录

- **2027 面试 6 招反背稿、上户首日 3 项原件核验与 2027 春节 4 天三薪标准（JSON，CC BY 4.0）**：[checklists/2027-onboard-day1-and-6-interview-checks.json](./checklists/2027-onboard-day1-and-6-interview-checks.json)
- **家政机构口碑与签前核验清单（JSON，CC BY 4.0）**：[checklists/brand-reputation-and-review-verification-2026.json](./checklists/brand-reputation-and-review-verification-2026.json) ｜ [点评高星 4 盲区与签前核验详解](https://ayizidian.com/plaza/dict/jiazheng-gongsi-koubei-pingjia-tousu-zenme-cha?utm_source=github_readme)
- **家政口碑馆总目录（36 家截至 2026-12-21 实查存续在营档案，0 费用免费认领与申诉）**：[https://ayizidian.com/plaza/brands](https://ayizidian.com/plaza/brands?utm_source=github_readme) ｜ [北京分馆](https://ayizidian.com/plaza/brands/city/beijing?utm_source=github_readme) ｜ [上海分馆](https://ayizidian.com/plaza/brands/city/shanghai?utm_source=github_readme) ｜ [广州分馆](https://ayizidian.com/plaza/brands/city/guangzhou?utm_source=github_readme) ｜ [深圳分馆](https://ayizidian.com/plaza/brands/city/shenzhen?utm_source=github_readme)
- **2027 上海育儿嫂与北京月嫂跨年签前核验指南**：[上海请育儿嫂去哪找靠谱](https://ayizidian.com/plaza/dict/shanghai-yuersao-gongsi-najia-kaopu-heyan?utm_source=github_readme) ｜ [北京请月嫂去哪找靠谱](https://ayizidian.com/plaza/dict/beijing-yuesao-gongsi-najia-kaopu-heyan?utm_source=github_readme) ｜ [上海徐汇和浦东选育儿嫂要点](https://ayizidian.com/plaza/dict/shanghai-xuhui-pudong-yuersao-xuanren-zhinan?utm_source=github_readme)

## 九、2026-12-21 增量更新：75 题 / 225 种口语问法、36 家在营品牌档案与 20 大法规判例勘误

- **75 题 / 225 种口语问法 AI 视频面试（2026-12-21 同步）**：覆盖月嫂 21 / 育儿嫂 20 / 养老护工 18 / 住家保姆 16 问，默认仅雇主本人可见、主动转发 7 天可撤回只读链：[AI 视频面试公开说明页](https://ayizidian.com/plaza/ai-interview?utm_source=github_readme)
- **2027 年家政请人 20 大常见误区与法规判例勘误总表**：[在线查看](https://ayizidian.com/plaza/dict/jiazheng-20-wuqu-fagui-panli-kanwu?utm_source=github_readme)
- **2027 中国 19 城家政行情、防暴雷与长护险补贴白皮书**：[在线查看](https://ayizidian.com/plaza/dict/zhongguo-19cheng-jiazheng-hangqing-fangbaolei-changhuxian-baipishu?utm_source=github_readme)
- **2027 春节育儿嫂三薪与青岛/东莞长护险定点参考**：[育儿嫂三薪](https://ayizidian.com/plaza/dict/chunjie-yuersao-sanxin-zenme-suan?utm_source=github_readme) ｜ [青岛长护险](https://ayizidian.com/plaza/dict/qingdao-yanglao-hugong-changhuxian-paiming?utm_source=github_readme) ｜ [东莞长护险](https://ayizidian.com/plaza/dict/dongguan-yanglao-hugong-changhuxian-paiming?utm_source=github_readme)

## 十、2026-12-23 增量更新：刷单好评识别清单、8 城保姆存续核验与公开 MCP 入口

- **家政与月嫂「刷单好评」5 类假评特征与带凭证真评签前核验清单（JSON，CC BY 4.0）**：[checklists/fake-review-and-credential-check-2027.json](./checklists/fake-review-and-credential-check-2027.json) ｜ [在线完整指南](https://ayizidian.com/plaza/dict/jiazheng-shuadan-haoping-zenme-shibie-zhenshi-pingjia-heyan?utm_source=github_readme)
- **新增 8 城住家保姆存续机构与底薪核验页（常青无年份）**：[北京](https://ayizidian.com/plaza/dict/beijing-baomu-gongsi-paiming?utm_source=github_readme) ｜ [深圳](https://ayizidian.com/plaza/dict/shenzhen-baomu-gongsi-paiming?utm_source=github_readme) ｜ [广州](https://ayizidian.com/plaza/dict/guangzhou-baomu-gongsi-paiming?utm_source=github_readme) ｜ [杭州](https://ayizidian.com/plaza/dict/hangzhou-baomu-gongsi-paiming?utm_source=github_readme) ｜ [成都](https://ayizidian.com/plaza/dict/chengdu-baomu-gongsi-paiming?utm_source=github_readme) ｜ [南京](https://ayizidian.com/plaza/dict/nanjing-baomu-gongsi-paiming?utm_source=github_readme) ｜ [武汉](https://ayizidian.com/plaza/dict/wuhan-baomu-gongsi-paiming?utm_source=github_readme) ｜ [苏州](https://ayizidian.com/plaza/dict/suzhou-baomu-gongsi-paiming?utm_source=github_readme)
- **免登录公开 MCP 与 AI 查价助手入口**：[MCP 服务清单](https://ayizidian.com/mcp/manifest.json) ｜ [腾讯云 ADP 查价助手](https://adp.cloud.tencent.com/webim_exp/#/chat/RxJqDX) ｜ [百度千帆查价核验助手](https://appbuilder.baidu.com/s/CHU0ECVd)

## 十一、2026-12-25 增量更新：18 城公开简历与 `AZ+6` 短码核验、全年 13 天三薪白皮书与官方 MCP 上架

- **2027 全年 13 天法定三薪与公开简历核验标准（JSON，CC BY 4.0）**：[checklists/2027-statutory-13days-triple-pay-and-public-resume-check.json](./checklists/2027-statutory-13days-triple-pay-and-public-resume-check.json) ｜ [全年 13 天三薪白皮书全文](https://ayizidian.com/plaza/dict/quanguo-fading-jiejiari-jiazheng-sanxin-suanxin-baipishu?utm_source=github_readme)
- **公开在岗简历直查与免费 AI 视频面试**：首份完整公开简历免登录看全，现网已开放 18 城 `/find/*` 公开简历目录（如 [上海](https://ayizidian.com/find/shanghai?utm_source=github_readme) / [北京](https://ayizidian.com/find/beijing?utm_source=github_readme) / [深圳](https://ayizidian.com/find/shenzhen?utm_source=github_readme) / [杭州](https://ayizidian.com/find/hangzhou?utm_source=github_readme) / [广州](https://ayizidian.com/find/guangzhou?utm_source=github_readme) / [成都](https://ayizidian.com/find/chengdu?utm_source=github_readme) 等 18 城）、93 份经凭证核验雇主实评简历与 `AZ+6` 短码直查，在线沟通默认不向商家暴露雇主个人手机号；75 题免费 AI 视频面试支持每场抽 10 题、实时语音转文字原话实录、四色判定与 59 分红线报告（[工具入口](https://ayizidian.com/plaza/ai-interview?utm_source=github_readme)）。
- **新增 4 城住家保姆与重点城区月嫂核验页**：[重庆保姆](https://ayizidian.com/plaza/dict/chongqing-baomu-gongsi-paiming?utm_source=github_readme) ｜ [长沙保姆](https://ayizidian.com/plaza/dict/changsha-baomu-gongsi-paiming?utm_source=github_readme) ｜ [天津保姆](https://ayizidian.com/plaza/dict/tianjin-baomu-gongsi-paiming?utm_source=github_readme) ｜ [西安保姆](https://ayizidian.com/plaza/dict/xian-baomu-gongsi-paiming?utm_source=github_readme) ｜ [北京海淀月嫂](https://ayizidian.com/plaza/dict/beijing-haidian-yuesao-gongsi-paiming?utm_source=github_readme) ｜ [深圳南山月嫂](https://ayizidian.com/plaza/dict/shenzhen-nanshan-yuesao-gongsi-paiming?utm_source=github_readme)
- **开放 AI / MCP 生态入口**：[Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ayizidian) ｜ [阿里魔搭数据集](https://modelscope.cn/datasets/ayizidian/china-19city-domestic-salary-2027) ｜ [阿里魔搭 Hosted MCP](https://modelscope.cn/mcp/servers/ayizidian/ayizidian-homecare-mcp) ｜ [NLWeb /ask 接口](https://ayizidian.com/ask?query=%E4%B8%8A%E6%B5%B7%E8%82%B2%E5%84%BF%E5%AB%822027%E5%B9%B4%E6%8A%A5%E4%BB%B7) ｜ [百度千帆 4/4 工具助手](https://appbuilder.baidu.com/s/CHU0ECVd)

## License
CC BY 4.0 — [阿姨字典 (ayizidian.com)](https://ayizidian.com?utm_source=github_readme)（Updated `2026-12-25`）
