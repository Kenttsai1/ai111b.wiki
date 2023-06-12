``` python
import openai
openai.api_key = ''
def translate_text(text, target_language):
    prompt = f"將以下字串翻譯成{target_language}: '{text}'"
    response = openai.Completion.create(
        engine='text-davinci-003',
        prompt=prompt,
        max_tokens=100,
        temperature=0.7
    )
    return response.choices[0].text
while True:
    print("翻譯語言:")
    target_language = input()
    print("翻譯文字:")
    text_to_translate = input()
    print(translate_text(text_to_translate, target_language))

```