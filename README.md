# LLM-GPT-2.0-124M-From-Scratch

![alt text](gpt2logo.png)

In this project I implemented GPT-2 auto regressive decoder only model architecture from scratch using Pytorch. During the process I also deeply explained each components like:

* Tokenizer (I also implemented and show demonstrative training of Byte Pair Encoder Tokenization. But I use OpenAI TikToken here.)
* Attention: Self Attention, Causal Attention, Multihead Attention
* Decoder block
* Temperature, Top K sampling
* Data preparation for training
* Pretraining and optimization.
* Fine tuning one pretrained model


![alt text](gpt2_124M_architecture.png)

![alt text](causal_self_attention.png)

Sub project:
1. Modified the model, fine tuned pretrained gpt-2 weights to do Classification fine tuning of Spam SMS Classification.
    model available at: [huggingface hub](https://huggingface.co/sagar2299/gpt2-sms-spam-detector)
    demo available at: [huggingface space](https://huggingface.co/spaces/sagar2299/spam-detector-demo) (This may be inactive)
