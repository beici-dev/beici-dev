**Geologist working on machine learning.** Background in mineralogy, petrology, ore deposits and
geochemistry. I build things that connect the two: quantitative mineral prospectivity, geochemical
data pipelines, and — on the infrastructure side — CPU inference and build systems.

### Mineral prospectivity from public data

[**bc-prospectivity**](https://github.com/beici-dev/bc-prospectivity) maps porphyry-Cu potential across
British Columbia from 65,008 stream-sediment samples and 15,142 mineral occurrences, all public.
Spatial block CV, AUC 0.879, top 10% of area captures 63% of known occurrences. The same pipeline
works for orogenic gold and skarn, and fails at chance level for magmatic Ni-Cu, where the deposit
footprint is far below the sampling resolution.

The write-up focuses on the methodological traps that make published numbers look better than they are:
random splits inflate AUC by 0.040, and detection-limit handling only matters for non-tree models.

### Tools

[**llama-ci-probe**](https://github.com/beici-dev/llama-ci-probe) builds and measures llama.cpp patches
on free GitHub Actions runners, before and after in the same job, so the two halves are comparable.

### In flight

- [llama.cpp #33961](https://github.com/ggml-org/llama.cpp/pull/33961) `cmake: make LLAMA_BUILD_SERVER=OFF build again`

### What I care about

Reproducible numbers over adjectives. If there is a claim about behaviour, there should be a command
that produces it.

---

**中文**：矿物学·岩石学·矿床学 × 地球化学背景，主要做矿产定量预测和地球化学数据管线。
[bc-prospectivity](https://github.com/beici-dev/bc-prospectivity) 用 BC 省公开化探数据和矿床库做成矿预测，
重点写方法的坑（随机划分虚高 0.040 AUC、未检出处理的模型依赖性、镍铜矿床的尺度失配）。
基础设施方面做 llama.cpp 的 CPU 推理与构建系统。