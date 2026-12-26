# OpenRouter – Aasan Hinglish Guide

OpenRouter ek **AI API gateway** hai. Iske through developer ek common API se kai AI companies ke supported models use kar sakte hain.

## Is repository mein kya milega?

1. [Introduction aur Architecture](docs/01-introduction-and-architecture.md)
2. [Features, Models aur Providers](docs/02-features-models-providers.md)
3. [Account Setup aur API Key](docs/03-account-setup.md)
4. [React + Node.js Practical Integration](docs/04-react-nodejs-integration.md)
5. [Security, Pricing aur Production Checklist](docs/05-security-pricing-production.md)
6. [Enterprise Use Cases aur Learning Roadmap](docs/06-enterprise-use-cases-roadmap.md)
7. [Visual Learning Guide - Theory, Diagrams aur Examples](docs/07-visual-learning-guide.md)

## OpenRouter kya karta hai?

Aapke application aur AI model provider ke beech ek common gateway ka kaam karta hai.

```text
React App
   |
Node.js Backend
   |
OpenRouter API
   |
Selected AI Model / Provider
   |
AI Response
```

## Visual learning preview

### OpenRouter architecture

![OpenRouter architecture](assets/openrouter-architecture.svg)

### Request lifecycle

![Request lifecycle](assets/request-lifecycle.svg)

### Model selection concept

![Model selection](assets/model-selection.svg)

More explanations and Mermaid diagrams: [Visual Learning Guide](docs/07-visual-learning-guide.md)

## Official links

- Website: https://openrouter.ai/
- Documentation: https://openrouter.ai/docs
- Models: https://openrouter.ai/models
- Pricing: https://openrouter.ai/pricing

## Important

- API key ko sirf backend par rakhein.
- Har model ki pricing aur capabilities alag ho sakti hain.
- Free model hone ka matlab unlimited usage nahi hai.
- Production mein authentication, rate limit, error handling aur usage monitoring zaroor lagayein.

**Language:** Easy Hinglish  
**Level:** Beginner to Advanced  
**Focus:** Concepts + Practical React/Node.js Integration
