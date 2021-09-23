Auto-detect language and translate sentences using Google Translate API. Support multiple languages.

## Usage

- Install library
```
pip install googletrans
```

- Example using auto-detecting language from text then translate it
```python
from googletrans import Translator

translator = Translator()

result = translator.detect(text)
src_lang = result.lang

result = translator.translate(text, src=src_lang , dest=dest_lang)
response = result.text
```

- For more infomation, see [documentations](https://py-googletrans.readthedocs.io/en/latest/)