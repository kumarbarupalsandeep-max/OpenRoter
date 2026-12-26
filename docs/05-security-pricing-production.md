# 5. Security, Pricing aur Production Checklist

## 1. Token kya hota hai?

AI models text ko tokens ke form mein process karte hain. Token hamesha ek poora word nahi hota; word ka part, punctuation ya characters ka group bhi ho sakta hai.

API usage mein aam taur par:
- Input tokens: prompt aur model ko diya gaya context.
- Output tokens: model ke response mein generated tokens.

## 2. Pricing kaise samjhein?

Model ke hisaab se input aur output token rates alag ho sakte hain. Image/audio jaise features ki pricing bhi alag ho sakti hai.

Model select karne se pehle check karein:

1. Input token price.
2. Output token price.
3. Context window.
4. Free usage limits.
5. Provider availability.
6. Additional platform/credit fees, agar applicable hon.

Current pricing: https://openrouter.ai/pricing

Pricing fixed maan kar code mein hardcode na karein. Current model page aur pricing page check karein.

## 3. API key security

- API key backend par hi rakhein.
- React frontend mein secret key kabhi expose na karein.
- .env ko .gitignore mein rakhein.
- GitHub repository mein real API key commit na karein.
- Key leak hone par revoke/rotate karein.
- Backend routes par authentication lagayein.
- Har user ke liye usage limit rakhein.

## 4. User input security

- Empty input reject karein.
- Input size limit karein.
- User permissions verify karein.
- Abuse aur spam rokne ke liye rate limiting lagayein.
- Sensitive information ko logs mein print na karein.
- Error response mein secret ya internal details expose na karein.

## 5. Privacy

OpenRouter selected provider/model tak request forward karta hai. Isliye sensitive data bhejne se pehle OpenRouter aur selected provider ki current privacy aur data retention policies check karein.

## 6. Reliability

- Timeout handling add karein.
- API failure par user-friendly message dikhayein.
- Retry carefully implement karein.
- Retry se duplicate cost ya repeated action na ho, iska dhyan rakhein.
- Routing/fallback settings ko test karein.
- Model unavailable hone par clear error show karein.

## 7. Production checklist

- [ ] API key backend environment variable mein hai.
- [ ] .env GitHub par push nahi hui.
- [ ] Authentication enabled hai.
- [ ] User input validation enabled hai.
- [ ] Rate limiting enabled hai.
- [ ] Usage/cost monitoring hai.
- [ ] Error handling hai.
- [ ] Timeout handling hai.
- [ ] Provider/model availability check hoti hai.
- [ ] Privacy policies review ki gayi hain.
- [ ] Logs mein secrets store nahi hote.
- [ ] Production CORS origin restricted hai.

Official resources:
- Docs: https://openrouter.ai/docs
- Pricing: https://openrouter.ai/pricing
- Models: https://openrouter.ai/models
