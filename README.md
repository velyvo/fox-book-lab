# 小鲸读书 · Fox-Envelope v1 公开互测库

小鲸读书 → 导入书籍 → 网络书库。仓库地址填 `https://github.com/velyvo/fox-book-lab`，分支填 `envelope-v1`，再选以下一个路径。三个目录各有独立书库 ID，内容来自本仓库已有的合成测试集。每档 3 个产品、A–D 四级、12 册、106 页。

| 路径 | 交付内容 | 公开测试口令 |
|---|---|---|
| [plain/catalog.json](plain/catalog.json) | 普通 JSON 和媒体 | 无 |
| [standard/catalog.fox](standard/catalog.fox) | 目录及单册清单加密，媒体可直接查看 | `Whale-Lab-21` |
| [full/catalog.fox](full/catalog.fox) | 目录、单册清单、封面及所有媒体逐文件加密 | `Whale-Lab-21` |

这是公开测试向量，所有人均可解锁。请勿将演示口令用于其他书库。保留根目录旧版样例，仅以上三个子目录参与本轮对照。

建议先选 D 级风筝册验证逐页原声、精讲、词位与练习，再测 A 级无声、B 级整轨和 C 级时间轴。首次解锁先取消或输入错误口令，再用正确口令导入。下载后离线重开。测试本地导入时只选其中一档的完整文件夹，或将该文件夹单独压缩，不要导入整个仓库。

Original synthetic fixtures for reader interoperability tests. Catalog format fox-catalog-v1.2. Use the repository address, branch `main` (legacy plain sample) and path `catalog.json`. All media paths are relative to their book manifest. The illustrations are geometry-based test cards. Speech is generated with eSpeak NG. Timing and vocabulary boxes are intended for UI tests.

A has pictures only. B has a whole track for manual page turns. C has a whole track with page timestamps. D has page narration, guided audio, word regions and a question. In Boats D only odd pages have guides.

| Product | Series | Level | Book | Pages | Audio |
| --- | --- | --- | --- | ---: | --- |
| Sky Club | First Words | A | [My First Kites](books/kite-a/book.json) | 4 | silent |
| Sky Club | First Words | B | [Look at the Kites](books/kite-b/book.json) | 6 | unaligned |
| Sky Club | Read Along | C | [Count the Kites](books/kite-c/book.json) | 8 | full |
| Sky Club | Read Along | D | [A Day with Kites](books/kite-d/book.json) | 12 | per_page |
| Harbor Club | First Words | A | [My First Boats](books/boat-a/book.json) | 4 | silent |
| Harbor Club | First Words | B | [Look at the Boats](books/boat-b/book.json) | 6 | unaligned |
| Harbor Club | Read Along | C | [Count the Boats](books/boat-c/book.json) | 8 | full |
| Harbor Club | Read Along | D | [A Day with Boats](books/boat-d/book.json) | 16 | per_page |
| Garden Club | First Words | A | [My First Flowers](books/flower-a/book.json) | 4 | silent |
| Garden Club | First Words | B | [Look at the Flowers](books/flower-b/book.json) | 6 | unaligned |
| Garden Club | Read Along | C | [Count the Flowers](books/flower-c/book.json) | 8 | full |
| Garden Club | Read Along | D | [A Day with Flowers](books/flower-d/book.json) | 24 | per_page |
