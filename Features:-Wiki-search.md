Simple search Wikipedia with a query.


## Usage

- Install library
```
pip install wikipedia
```

- Example search a query
```python
import wikipedia

# Set language
wikipedia.set_lang("vi")

try:
    response = wikipedia.summary(query, sentences=5) # number of sentences to return
except wikipedia.exceptions.DisambiguationError as e:
    response = "Try one of these options: \n" 
    for idx, opt in enumerate(e.options[:5]):
        response += f"{idx}. {opt}\n"
except wikipedia.exceptions.PageError as e:
    response = f"{query} not found on Wikipedia"
```

- For more infomation, see [original repo](https://github.com/goldsmith/Wikipedia)