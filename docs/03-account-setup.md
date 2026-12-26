# 3. Account Setup aur API Key

## Step 1: Website open karein

https://openrouter.ai/ par jaakar account create ya sign in karein.

## Step 2: API key banayein

1. Dashboard open karein.
2. API Keys section par jaayein.
3. Create Key option select karein.
4. Key ko secure jagah par save karein.
5. Key ko kisi ke saath share na karein.

Dashboard ka layout waqt ke saath badal sakta hai. Agar menu ka naam alag ho, official documentation follow karein.

## Step 3: Model choose karein

https://openrouter.ai/models par jaayein.

Model choose karte waqt ye check karein:

- Model ka exact ID
- Input aur output pricing
- Context length
- Supported modalities
- Tool/function calling support, agar zaroorat ho
- Availability aur usage limits

## Step 4: Free aur paid usage

Kuch models ya usage options free ho sakte hain, lekin un par limits ho sakti hain. Paid models ke liye credits/billing ki zaroorat ho sakti hai.

Exact pricing aur current plan conditions yahan check karein:

https://openrouter.ai/pricing

## API key ko safe kaise rakhein?

- API key React ke code mein mat likhein.
- API key ko GitHub par commit mat karein.
- Backend ki .env file mein rakhein.
- .env ko .gitignore mein add karein.
- Key leak ho jaaye to dashboard se revoke/rotate karein.

## Example .env

```env
OPENROUTER_API_KEY=your_api_key_here
PORT=5000
```

Ye placeholder hai. Apni real key ko public documents ya screenshots mein share na karein.
