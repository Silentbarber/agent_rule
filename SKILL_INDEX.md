# 本地 Skill 路由索引

这里记录本机可用 skill 的名称和适用场景，帮助选择入口。执行前必须读取对应的 `SKILL.md`，并按其当前版本的要求操作。skill 有重叠时选择最贴合交付物的入口，必要时组合使用，避免重复跑完整流程。

## 怎么选择

1. 根据用户要交付的结果选择 skill，而不是只看任务中出现的名词。
2. 明确指出使用原因，首次使用时告知用户。
3. 读取 skill 及它明确引用的必要资源，确认前置输入、工具、限制、验证和输出位置。
4. 先用主 skill 建立流程，再按具体缺口调用专门 skill。用户指定的技能优先，用户要求仍优先于技能中的默认建议。
5. 最后验证产物，并报告实际读取和使用的 skill。未读取的 skill 不要声称已遵循。

## 文献发现、综述和论文分析

- `paper-search` 用于发现论文和核对元数据。
- `literature-scout`、`academic-research-suite`、`nature-academic-search` 用于结构化多源检索和证据整理。
- `systematic-literature-review` 用于预先定义协议、筛选、去重和可复现综述。
- `paper-analyst`、`nature-reader` 用于深入分析论文。需要图表和原文锚点时不要只看摘要。
- `nature-citation`、`nature-ref-verifier` 用于引用和参考文献核验。
- `nature-downloader` 用于授权范围内的资料获取。不可用来源要记录，不从不明或受保护来源绕过访问限制。
- `survey-director`、`survey-writer`、`research-proposal`、`nature-proposal-writer`、`clarify-research-idea` 用于研究设计、综述写作和问题收敛。
- `nature-writing`、`nature-polishing`、`quality-editor`、`aigc-reduce` 用于写作、润色和质量检查。不得借润色新增无证据的主张。
- `nature-reviewer`、`academic-paper-review` 用于审读论文；`nature-response` 用于组织审稿意见回复。
- `nature-data`、`nature-statistics`、`nature-experiment-log` 分别用于数据政策与存储、统计规划和实验记录。
- `nature-literature-pipeline` 用于 Nature 工作流的文献流水线，`nature-paper-to-patent` 用于有明确证据支持的论文到专利转化。
- `nature-figure` 用于科学图表设计，`nature-paper2ppt` 用于论文到 PPT 的转换。

## 文档、幻灯片、表格和 PDF

- `documents:documents` 处理 Word 类文档创建与编辑。
- `presentations:Presentations` 或本地 `paper-slide-deck` 用于演示文稿。前者处理通用 deck 工作流，后者侧重论文到幻灯片。
- `spreadsheets:Spreadsheets` 和 `spreadsheets:excel-live-control` 分别用于工作簿建模与实时 Excel 控制。先确认任务是文件编辑还是实时界面操作。
- `pdf:pdf` 用于 PDF 页面读取、转换和编辑。
- `ppt-master` 是本地演示制作 skill，使用前检查它的实际输出约束，避免与另一套 deck 流程重复。
- `notion-knowledge-capture`、`notion-research-documentation` 用于 Notion 知识捕获和研究文档化。

## 代码、工具、架构和安全

- `reverse-engineer-anything` 用于从已有制品理解行为，先采用只读检查。
- `cli-creator` 用于 CLI 设计和实现。
- `security-best-practices` 用于按语言和框架审查代码安全。
- `security-threat-model` 用于基于仓库证据建立威胁模型。
- `openai-docs` 用于 OpenAI 官方文档相关任务，遇到版本变化时核对当前官方资料。
- `chatgpt-apps` 用于 ChatGPT 应用集成开发。
- `define-goal` 用于将模糊请求变成目标和验收标准。

## AI、RAG、模型与数据

- `rag-blueprint` 用于定义 RAG 架构，`rag-eval` 用于评估设计，`rag-perf` 用于性能分析。
- `huggingface-best` 用于选型和常见流程入口；按工作阶段使用 `huggingface-datasets`、`huggingface-local-models`、`huggingface-llm-trainer`、`huggingface-community-evals`、`huggingface-trackio`、`huggingface-gradio`、`huggingface-paper-publisher`、`huggingface-tool-builder`、`huggingface-papers`、`huggingface-vision-trainer` 或 `huggingface-zerogpu`。
- `hf-cli` 用于 Hugging Face 命令行，`transformers-js` 用于 JavaScript Transformers，`train-sentence-transformers` 用于句向量模型训练。
- `nemo-retriever`、`nemo-data-designer-plugin`、`nemo-evaluator-plugin` 和 `nemotron-customize`、`nemotron-retrieval-recipes` 用于相应 NVIDIA NeMo/Nemotron 组件。
- `jupyter-notebook` 用于 Notebook 工作流。最终分析应有可复现的依赖、输入和执行说明。
- `accelerated-computing-cudf`、`cupynumeric-install`、`cupynumeric-parallel-data-load` 用于对应 GPU 数据工具和环境任务。
- `embedded-power-design`、`sensor-time-sync` 和 `lidar-hardware-selection` 用于各自的工程设计任务，按实际器件和应用要求核验输入条件。

## 视觉、CAD、工程与视频

- `imagegen` 用于生成和编辑图像。先定义用途、尺寸、构图和约束，生成后检查文字、主体和边缘。
- `figma`、`figma-generate-design`、`figma-use` 分别覆盖 Figma 相关设计工作流、生成设计和界面操作。
- `screenshot` 用于屏幕截图工作流，`visualize:visualize` 用于需要视觉解释的交互式图表。
- `cad`、`solidworks-automation` 及其工程图、孔、倒角和 vibecad 子技能用于 CAD 建模和输出。
- `autocad-automation` 用于 AutoCAD 操作。确认单位、基准、版本和导出格式。
- `physical-ai-neural-reconstruction`、`physical-ai-video-data-augmentation` 和 `lidar-hardware-selection` 用于相应三维重建、视频增强和硬件选型。
- `vss-ask-video`、`vss-search-archive`、`vss-summarize-video`、`vss-query-analytics` 处理视频查询、搜索和摘要。
- `vss-deploy-dense-captioning`、`vss-deploy-detection-tracking-2d`、`vss-deploy-detection-tracking-3d`、`vss-deploy-video-embedding` 处理视频模型部署。
- `vss-generate-video-calibration`、`vss-generate-video-report` 处理校准数据和视频报告。
- `sensor-time-sync` 用于传感器时间同步，`embedded-power-design` 用于嵌入式电源设计。

## 组合示例

### 论文转成演示文稿

先用 `nature-reader` 或 `paper-analyst` 核验论点和图表，再用 `nature-paper2ppt` 或 `paper-slide-deck` 生成演示文稿，最后按 `DOCUMENTS.md` 检查并运行所选 skill 要求的 QA。

### 研究综述

先用 `clarify-research-idea` 界定问题，再按协议使用 `systematic-literature-review` 或 `literature-scout`，用 `nature-citation` 和 `nature-ref-verifier` 核验关键来源，最后用 `quality-editor` 做表达和一致性检查。

### 代码库安全审查

先用 `reverse-engineer-anything` 确认入口、边界和技术栈，再用 `security-threat-model` 建模，最后用 `security-best-practices` 审查实现。只读发现和代码修改分开委派。

### 论文修改与回复

用 `nature-reviewer` 或 `academic-paper-review` 建立逐条意见，用 `nature-response` 组织回复，用 `nature-writing` 修订文本，最后由 `nature-ref-verifier` 核验引用并按 `DOCUMENTS.md` 检查导出件。

## 可用性说明

skill 清单会随安装和版本变化。该索引以生成时本机可见的名称为基础，可能没有覆盖插件提供的所有子 skill。发现索引名称不存在时，以当前 skill 清单和实际文件为准。不要为了匹配本索引而猜测路径或伪称使用。
