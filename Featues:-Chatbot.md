Apply GPT-3 models to solve natural language processing tasks such as question answering, chatting, telling stories or even generating code.

## What is GPT-3 ?

> Generative Pre-trained Transformer 3 (GPT-3) is an autoregressive language model that uses deep learning to produce human-like text. It is the third-generation language prediction model in the GPT-n series (and the successor to GPT-2) created by OpenAI. GPT-3's full version has a capacity of 175 billion machine learning parameters - Source: Wikipedia

## Usage

- To use it, GPT-3 is open for Beta registration. Go to their [webpage](https://openai.com/blog/openai-api/) and join the waitlist. It will be free to use for around 3~4 months or until using maximum queries.

- Install library
```
pip install openai
```

- Example API call
```python
import openai
model = openai.Completion
result = model.create(
            engine="davinci",
            prompt=prompt,
            temperature=0.9,
            max_tokens=150,
            top_p=1,
            frequency_penalty=0.0,
            presence_penalty=0.6,
            stop=["\n", " Human:", " AI:"]
        )
```

- For more usage, look into their [documents](https://beta.openai.com/docs/introduction/overview)
