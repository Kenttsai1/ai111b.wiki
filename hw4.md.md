# 習題 4 -- 請呼叫 openai api 寫一個程式或系統
## 來源於CHATGPT
# 智能推薦系統：

### 基於 OpenAI 的模型和大量用戶數據，開發一個智能推薦系統，可以根據用戶的偏好和行為來推薦電影、書籍、音樂、新聞等內容。
### 這個系統可以使用 OpenAI 的模型來分析用戶的歷史數據，並生成個性化的推薦結果。

## 以下為程式碼

``` python
import openai

# SET OpenAI API KEY
openai.api_key = 'YOUR_API_KEY'

# 用户歷史數據
user_history = [
    '喜歡科幻電影',
    '喜歡閱讀小說',
    '喜歡摄影和旅行',
    '喜歡流行音樂'
]

# 獲取推薦
def get_recommendations(user_history):
    prompt = '用戶喜好：\n' + '\n'.join(user_history) + '\n推薦：'

    response = openai.Completion.create(
        engine='text-davinci-003',  # 選擇合適的模型引擎
        prompt=prompt,
        max_tokens=50,  # 生成的推薦文本長度
        n=5,  # 返回的推薦数量
        stop=None,  # 自地義停止標記，用于结束生成
        temperature=0.7,  # 控制生成的多樣性
        top_p=1.0,  # 控制生成的多樣性
        frequency_penalty=0.0,  # 控制生成的多樣性
        presence_penalty=0.0,  # 控制生成的多樣性
    )

    recommendations = response.choices

    return recommendations

# 獲取用户推薦
recommendations = get_recommendations(user_history)

# 打印推薦结果
print("推薦结果：")
for i, rec in enumerate(recommendations):
    print(f"{i+1}. {rec.text.strip()}")


```
在上述代碼中，我們首先設置 OpenAI API 密鑰，確保你將 YOUR_API_KEY 替換為你自己的 API 密鑰。然後，我們定義了用戶的歷史數據 user_history，其中包含用戶的喜好和興趣。

get_recommendations 函數使用 OpenAI 的文本生成模型，將用戶歷史數據作為輸入提示，生成一些推薦結果。我們使用 openai.Completion.create 方法來發起 API 請求，指定模型引擎、輸入提示、生成參數等。

最後，我們調用 get_recommendations 函數獲取推薦結果，並將其打印出來。

請注意，這只是一個簡單的示例代碼，實際應用中可能需要更多的邏輯和數據處理。你可以根據自己的需求進行修改和擴展，例如添加更多的歷史數據、調整生成參數、添加數據過濾或排序等。
