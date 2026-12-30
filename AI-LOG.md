# AI log

## 1. Which tool and which model did you use?

- **Coding tool:** OpenCode
- **Coding model:** [ADD MODEL NAME] ([ADD HUGGING FACE LINK])
- **Model inside the tool:** OpenRouter's free router (`openrouter/free`), which can pick a different model each time. In one test it used [NVIDIA Nemotron 3 Ultra](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16).

## 2. Which prompt helped you the most, and why?

> a beginner opens a github repo and wants to run, test or use it. they get stuck because they dont know how to run it, or whether it is safe. my tool will help them by analysing the repo, giving a brief idea of whata is inside and a guide to run it.
>
> i am a beginner . ask me questions one at a time , then help me plan the smallest version of this tool. explain in simple words. dont write code yet

It stated the problem before any code. Asking for one question at a time and the smallest version turned a big idea into steps I could follow and test.

## 3. When was the AI wrong? How did you find out, and what did you do?

The AI's README viewer did not show all images correctly. I noticed an image was missing and gave it the link I was testing (`tinygrad/tinygrad`). The AI read that README and found that its code fixed `<img src>` paths but missed the `<source srcset>` path used for the logo. It then fixed both.

## 4. Which important decision did you make yourself, and why?

The tool must never say a repo is safe or dangerous. It only shows facts to check and why they matter. A license, a date and an issue count cannot prove that code is safe, and a beginner might trust a "safe" label too much.
