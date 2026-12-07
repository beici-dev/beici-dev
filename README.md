### Hi

I work on the boring parts of [llama.cpp](https://github.com/ggml-org/llama.cpp): CPU threading, the
build system, and the tests. No GPU here, so CUDA, Vulkan, SYCL and Metal are outside what I can
measure.

### Tools

[**llama-ci-probe**](https://github.com/beici-dev/llama-ci-probe) is a build-and-measure harness for
llama.cpp patches. It runs the same clone, build and measurement before and after a patch in one
GitHub Actions job, so the two halves are comparable. Three worked cases: CPU affinity, an Android
platform guard, and MinGW builds.

### In flight

- [llama.cpp #33961](https://github.com/ggml-org/llama.cpp/pull/33961) `cmake: make LLAMA_BUILD_SERVER=OFF build again`

### What I care about

Reproducible numbers over adjectives. If a claim about behaviour is in a pull request, there should be
a command that produces it.

---

中文：主要在 llama.cpp 的 CPU 线程、构建系统和测试上做小改动。没有 GPU，所以不碰 CUDA / Vulkan / SYCL。
工具 [llama-ci-probe](https://github.com/beici-dev/llama-ci-probe) 用免费的 GitHub Actions 在同一个 job 里做打补丁前后的对照测量。