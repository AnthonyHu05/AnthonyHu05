## Hi, I'm Anthony Hu

Math-CS undergrad at **UC San Diego** (B.S. expected 2028). I work on **LLM agents, evaluation, and multimodal learning**: building benchmarks that measure what models actually do, and post-training models to do it better.

[Website](https://anthonyhu05.github.io) · [Google Scholar](https://scholar.google.com/citations?user=fmBLxjUAAAAJ) · [LinkedIn](https://www.linkedin.com/in/anthony-hu05) · [CV](https://anthonyhu05.github.io/cv.pdf)

### Research

**RoboClock: A Unified Benchmark for Time-Aware Robotic Intelligence** (2nd author)
[Paper](https://arxiv.org/abs/2611.32233) · [Project](https://roboclockai.github.io/) · [Code](https://github.com/roboclockai/roboclock)
- 60 manipulation tasks across 5 domains in Isaac Sim, with a latency-aware protocol where the clock keeps running while the model thinks.
- I designed 10 of the tasks and ran the evaluation of VLA and world-action-model policies; across 30+ methods, the best reaches only 8.3% temporal success on Easy tasks.

**Overscope: Benchmarking Unauthorized Side Effects of LLM Agents** (in progress, UCSD Shang Data Lab)
- Terminal and computer-use tasks that measure when agents take actions the user never authorized, scored by a deterministic harness with code probes.
- Evaluating frontier and open-weight models across OpenHands, Codex CLI, and Claude Code; post-training Qwen with SFT and GRPO to reduce overscope.

**EgoPVA** and **GazeField** (under review, UCSD Integrated Systems Neuroengineering Lab)
- Egocentric benchmark of when and where AI-glasses wearers must look closely, with LoRA-fine-tuned Qwen VLMs as verifiers.
- Fast eye-tracking realignment for AI glasses; INT8-quantized pupil segmentation running on CPU.

### Industry

**JD.com, Multimodal Lab**: built and deployed **SVT (Semantic Video Transition Detector)** to clean the pretraining corpus of a large video generation model (TransNetV2 + DINOv2 + 1D-CNN verifier, FP16 batched inference behind a FastAPI service).

### Tools

Python · C/C++ · PyTorch · Hugging Face Transformers · vLLM · LLaMA-Factory · Docker · Linux · ONNX Runtime · FastAPI
