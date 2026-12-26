# 2. Features, Models aur Providers

## 1. Multiple AI models

OpenRouter par kai providers ke supported models mil sakte hain. Examples:

- OpenAI ke GPT models
- Anthropic ke Claude models
- Google ke Gemini models
- DeepSeek models
- Meta ke Llama models
- Mistral models

Model availability badal sakti hai. Current list yahan check karein: https://openrouter.ai/models

## 2. Model ID kya hoti hai?

Har model ka ek identifier hota hai. API request mein model field se batate hain ki kaunsa model use karna hai.

```js
model: "provider/model-name"
```

Upar diya gaya text sirf format samjhane ke liye hai. Actual model ID Models Directory se copy karein.

## 3. Model switching

Agar app mein model selection diya hai, to user alag model choose kar sakta hai. Backend selected model ID ko validate karke request mein bhej sakta hai.

Model badalne se cost, speed, answer quality, context length aur supported features badal sakte hain.

## 4. Provider routing

Kabhi ek hi model ko alag providers serve karte hain. OpenRouter ke routing options request ko available provider tak pahunchane mein help kar sakte hain.

Routing ke liye price, speed, availability aur reliability jaise factors relevant ho sakte hain. Exact behavior configuration aur current documentation par depend karta hai.

## 5. Fallback

Fallback ka matlab hai primary option fail ya unavailable hone par alternate option try karna.

Fallback ko production mein test karein. Ye assume na karein ki har failure par automatic alternate model select ho jayega. Supported routing/fallback settings configure karni hoti hain.

## 6. Streaming

Streaming mein AI response ek saath aane ke bajay chhote-chhote parts mein aata hai. Isse chat app mein typing effect dikhaya ja sakta hai.

```text
Chunk 1: Hello
Chunk 2: Hello, how
Chunk 3: Hello, how are
Chunk 4: Hello, how are you?
```

## 7. Multimodal features

Kuch models text ke alawa image, audio ya doosre media formats ko support kar sakte hain. Har model har feature support nahi karta.

Request bhejne se pehle model page par modalities aur supported parameters check karein.

## 8. Usage tracking

Dashboard/activity mein available information ke through requests aur usage ko monitor kiya ja sakta hai. App ke andar apne users ke liye alag usage tracking bhi implement karein.

## Quick comparison

| Feature | Simple meaning |
|---|---|
| Model | AI system jo answer generate karta hai |
| Provider | Company/service jo model host ya serve karti hai |
| Routing | Request ko provider tak pahunchana |
| Fallback | Alternate option try karna |
| Streaming | Response ko parts mein dikhana |
| Token | Text ka chhota processing unit |

Official links:
- Models: https://openrouter.ai/models
- Docs: https://openrouter.ai/docs
