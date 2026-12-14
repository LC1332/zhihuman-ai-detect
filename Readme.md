# Zhihuman: Paired Segment by Segment—An Empirical Study of Detecting AI-Generated Chinese Text
# 人乎: 片段匹配下的AI中文文本检测实践

李鲁鲁, 朱思博, 黄泓森， 张澍

![项目效果图](assets/project-demo.png)

本项目是一个build in public的项目，这个repo主要用来存储技术报告、指引模型、chrome插件、数据集、项目文档的位置，以及规划记录整体项目的进展。


| 资源 | 详细 | 链接 |
| --- | --- | :---: |
| 最新模型(Hugging Face) | 目前最新模型fp16 | [🤗](https://huggingface.co/chengli-thu/laya-multilingual-zh-ai-detector-023 "在 Hugging Face 查看最新模型") |
| 最新模型（model scope） | 目前最新模型fp16 | [🤖](https://modelscope.cn/models/LuoTuo2023/laya-multilingual-zh-ai-detector-023 "在 ModelScope 查看最新模型") |
| 开源数据集 | 目前知乎+iclr | [📊](https://huggingface.co/datasets/chengli-thu/detect-ai-aligned-pairs "查看开源数据集") |
| Chrome 插件（欢迎安装） | 人乎 chorme插件 | [🧩](https://chromewebstore.google.com/detail/%E4%BA%BA%E4%B9%8E/lpipdnncdhocbkjcdcmdbfnfmcbogdio "安装人乎 Chrome 插件") |
| 知乎文档 | 为了搞清楚知乎上到底有多少AI，我自己忍不住训了个人机检测模型 | [📝](https://zhuanlan.zhihu.com/p/2112117115834712900 "阅读知乎宣传文档") |

# TODO List

- [ ] 新建github repo，开始编写tech report
- [ ] 重制数据集（zhihu hardneg，novel hardneg，并且发布）
- [ ] 在hf，modelscope模型页上更新github的引用
- [ ] 完成techreport
- [ ] 发布arxiv
- [ ] 在hf modelscope上更新tech report的引用

# 引用

如果你在你的研究中使用了我们的模型、数据集或者插件，请引用这个github repo

```
@misc{li2026zhihuman,
  author       = {Li, Cheng and Zhu, Sibo and Huang, Hongsen and Zhang, Shu},
  title        = {{Zhihuman: Paired Segment by Segment---An Empirical Study of Detecting AI-Generated Chinese Text}},
  year         = {2026},
  howpublished = {GitHub repository},
  url          = {https://github.com/LC1332/zhihuman-ai-detect}
}
```

（tech report还在写，完成之后这个bibtex会被更新为arxiv）