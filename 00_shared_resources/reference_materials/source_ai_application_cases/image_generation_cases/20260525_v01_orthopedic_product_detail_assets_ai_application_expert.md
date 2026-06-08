# 骨科耗材商品详情页生图素材包

日期：2026-05-25  
版本：v01  
责任目录：`05_ai_application_expert`  
适用课程：生图教程 PPT  
建议使用环节：135-165 分钟“企业实操”

## 素材定位

这组素材用于后半段“企业实操”：基于真实骨科耗材/设备主图，生成商品详情页、产品宣传图或企业服务介绍封面。

课堂重点不是讲具体医疗疗效，而是让学员练习：如何把产品图片、使用场景、目标受众、画面标准和合规限制写进生图提示词。

## 已归档素材

| 编号 | 产品素材 | 归档路径 | 建议用途 |
| --- | --- | --- | --- |
| 01 | 空心骨钉 | `05_ai_application_expert/image_generation_cases/assets/orthopedic_product_detail/20260525_v01_orthopedic_cannulated_screw_main.png` | 商品详情页主视觉、产品结构展示 |
| 02 | 锁定接骨板组合 | `05_ai_application_expert/image_generation_cases/assets/orthopedic_product_detail/20260525_v01_orthopedic_locking_plate_set_main.jpg` | 多规格产品组合展示、详情页卖点图 |
| 03 | 肱骨髓内钉 | `05_ai_application_expert/image_generation_cases/assets/orthopedic_product_detail/20260525_v01_orthopedic_humeral_intramedullary_nail_main.png` | 临床应用场景示意、器械系统展示 |
| 04 | 人工髋关节股骨柄 | `05_ai_application_expert/image_generation_cases/assets/orthopedic_product_detail/20260525_v01_orthopedic_hip_femoral_stem_main.png` | 高端产品宣传图、材质质感展示 |
| 05 | 脊柱钉棒系统 | `05_ai_application_expert/image_generation_cases/assets/orthopedic_product_detail/20260525_v01_orthopedic_spinal_screw_rod_system_main.png` | 脊柱产品宣传图、后续重点生图案例 |
| 06 | 膝关节假体组件 | `05_ai_application_expert/image_generation_cases/assets/orthopedic_product_detail/20260525_v01_orthopedic_knee_prosthesis_components_main.png` | 关节产品详情页、结构拆解展示 |
| 07 | 部分膝关节假体 | `05_ai_application_expert/image_generation_cases/assets/orthopedic_product_detail/20260525_v01_orthopedic_partial_knee_prosthesis_main.png` | 产品组合展示、详情页封面图 |

## 推荐课堂用法

建议优先选 **05 脊柱钉棒系统** 做主案例，因为前面提示词工程已经使用了“骨科脊柱产品 / 经销商内部培训”的业务语境，衔接最自然。

讲师可以这样过渡：

“刚才我们用提示词工程写了一篇骨科脊柱产品的业务文案。现在换成图片任务，同样要说清楚：产品是什么、给谁看、用在什么页面、画面要传达什么专业感、哪些医疗表达不能越界。”

## 商品生图提示词结构

```text
请基于上传的[产品主图]，生成一张[用途]。

主体是[具体产品名称]，请保持产品核心结构、形态比例、材质质感和关键部件，不要改变产品类型，不要生成错误医学结构。

画面风格是[医疗器械企业官网/商品详情页/展会宣传封面/经销商培训物料]，整体专业、干净、可信，符合 B 端医疗器械传播审美。

场景是[洁净白色产品摄影棚/蓝白科技医疗背景/骨科产品展示台/企业培训课件封面]，背景不能喧宾夺主，产品是画面主角。

整体氛围是[专业、精密、可靠、临床友好、科技感]，避免夸张营销感。

细节要求：[高清产品摄影、金属材质真实、边缘锐利、柔和阴影、蓝白灰配色、可留出标题区]。
不要文字、不要 logo、不要水印、不要人体手术血腥画面、不要疗效承诺、不要夸张医疗场景。
输出比例为[16:9/4:3/1:1/详情页长图比例]。
```

## 课堂对比建议

| 版本 | 提示词写法 | 预期教学点 |
| --- | --- | --- |
| 普通提示词 | 帮我做一张骨科产品详情页图 | 需求太模糊，AI 可能乱加场景、乱改产品 |
| 工程化提示词 | 明确产品、用途、受众、风格、合规限制 | 输出更接近企业物料，可控性更高 |
| 迭代提示词 | 保持产品结构不变，背景更干净，留出标题区 | 展示“先出图，再优化”的工作方式 |

## 合规与风险提醒

- 不把产品图生成为真实手术画面，避免血腥、创口、患者隐私。
- 不出现“治愈、保证、最佳、无风险”等医疗疗效承诺。
- 不生成未经确认的品牌 logo、注册证号、产品参数或临床数据。
- 不把 AI 生成图当作真实产品说明书或监管材料，只作为视觉创意和课堂练习。
- 如果用于对外传播，需要由企业、法务、合规或医学团队审核。

## 给 PPT 视觉设计 Agent 的要求

- 企业实操页优先使用蓝白灰科技医疗风格，与课程主视觉一致。
- 产品必须是画面主角，不能被复杂背景淹没。
- 对比页建议采用“原始产品图 / 普通提示词效果 / 工程化提示词效果”三栏。
- 如果后续生成详情页长图，可拆为：封面主视觉、卖点区、场景区、合规提醒区。
