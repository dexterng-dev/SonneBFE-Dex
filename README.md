# SonneBFE-Dex™: a home AI that does not depend on the cloud

**1st edition: 22 December 2026 (US Eastern Time)**

An idea, shared so that others can think about it and invent more.

## Why

Most of us now rely on cloud AI. It is powerful, but your data leaves your home, the price and limits are set by someone else, and it stops when your access stops. I want to see how much a consumer computer can do by itself.

## The idea

Do not ask one model to do everything. Give the work to the part that suits it.

- **dex-think: a large model that thinks.** Heavily compressed to fit a home computer. It is slow, and it handles the harder questions.
- **dex-fast: a small model that is quick.** Trained by you for a few narrow jobs. It does not need to know the world.
- **Facts stay in your own files and databases**, not inside the model.
- **Ordinary code checks the answers.** One AI does not mark another AI's work.
- **A person decides** anything that matters.

Others are exploring similar ideas, such as model routing and small task-trained models. I do not claim to be first. This is my own way of putting them together for a home.

## Where I am

I am trying this on a laptop with a 6 GB graphics card, using open-weight Qwen models: a 35B mixture-of-experts model and a 0.8B model.

- The small model, after my own training, answered 296 of 300 database test questions correctly on made-up data.
- It still failed my safety bar: it did not refuse often enough, and twice it reached for data it should not touch.
- The large model is usable but slow.

It is not finished. I also used cloud AI to help build it. Running without it is the goal, not yet the fact.

## Questions for you

- Which daily jobs can a small home model really do well?
- How do we let a small model say "I do not know"?
- What checks can plain code do, so that we do not have to trust the model?
- What would make this easy enough for a family to use?

## Author and licence

Idea and direction: NGOKSHING NG (Dexter). Written with help from SonneBFE, my own AI system setup, which runs on third-party AI models.
Copyright 2026 the author.

**The ideas here are free for everyone to use, build on and improve. There is no fee.**

**Please share it kindly:**

- You are welcome to copy and adapt this text. The licence asks one thing in return: credit NGOKSHING NG (Dexter), link to the licence and say what you changed.
- If the idea helps you build something, we would love to hear about it, and a friendly mention would make our day.
- We kindly ask you to give your own creation its own name, and leave SonneBFE-Dex with us. The licence does not cover the name.

This text is licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The licence covers this text only. No software, data or model is released with it.

Qwen is a trademark of its owner. This project is not affiliated with or endorsed by the makers of Qwen.
