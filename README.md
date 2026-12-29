# Book2Braille · 中文数学盲文转写与校对

把讲义或试题粘贴进来，先看汉字上方的拼音，再对照下方的盲文。发现读音不对，点一下汉字就能改。老师即使不熟悉盲文，也能参与第一轮校对。

![对照校对界面。第一行是英文单词 Python，行字标黄，可点击修改读音。](对照校对.png)

## 试用版在哪里？

请查看 [Releases 发布页](https://github.com/Nancy-CABNU-042/Book2Braille/releases)。仅下载与你的系统对应的安装包。若没有对应附件，该平台暂未开放下载。GitHub 的 Source code 压缩包只包含本页资料。

**安全提示**　Mac 试用版仅有本机临时签名，未经 Apple 公证。Windows 测试包尚无发布者签名，尚未在 Windows 真机验收。系统可能提示无法验证开发者或阻止启动。遇到警告请停止安装，保留提示文字并咨询管理员。请勿关闭系统安全防护。

## 第一次试用

1. 打开 Book2Braille Beta，点 **试试例题**，也可以粘贴下面这段话。

   > 第一行是英文单词 Python。第二行是数学公式 $y=2x+1$。

2. 点 **转成盲文**。这里的“行”读 háng。点击汉字可以检查和修改读音。黄色提示只覆盖部分疑点，仍需通读。
3. 切到 **中盲排版对照** 查看实际分行和分页。默认每行 30 方，也可选择 28、32 或 40 方。
4. 保存 Unicode 盲文 TXT 供兼容设备试读，或导出 BRF 供刻印试排。

## 适用范围

- 默认在本机离线处理。主动选择外部服务时，相关内容会发送给所选服务。
- 支持整理好的文本、Markdown 和 LaTeX 数学公式。英文夹写按中文文稿的外文字母处理，尚未支持完整的统一英语盲文（UEB）。
- 扫描件、Word 和 PDF 请先整理成文本。当前版本不生成触觉图。复杂公式、表格和分页请重点复核。
- 尚未完成盲文打印机和视障读者验收。请勿直接将自动生成的初稿用于正式考试。

## 后续计划与反馈

我们会继续改善安装体验、公式检查和排版，完善文稿整理指南。计划在 arXiv 文稿完成后另行公开完整源码。

欢迎通过 [Issues](https://github.com/Nancy-CABNU-042/Book2Braille/issues) 提交最小示例、预期结果、系统版本和纸宽。请勿公开学生信息、未公开试题或其他敏感材料。

## 许可与致谢

本仓库原创内容采用 [Apache License 2.0](LICENSE)。第三方材料保留各自许可，详见 [NOTICE](NOTICE)。

感谢 SimpleTex contributors 的 [Horizon Braille 离线核心](https://github.com/Surd-AI-Research/horizon-braille/tree/687c45d21e48b20c8b9cb83bd033d6f67e0b42a8)，以及 [KaTeX](https://github.com/KaTeX/KaTeX) 和 [pinyin-pro](https://github.com/zh-lx/pinyin-pro)。离线读音与分词模型基于 [MacBERT](https://huggingface.co/hfl/chinese-macbert-base) 和 [中文 ELECTRA](https://huggingface.co/hfl/chinese-electra-180g-small-discriminator) 微调并导出为 ONNX。
