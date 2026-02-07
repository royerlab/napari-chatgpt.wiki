# How to Obtain API Keys for Use with Omega

Omega supports multiple LLM providers through the [LiteMind](https://github.com/royerlab/litemind) library. You need an API key from **at least one** provider to use Omega. You can configure multiple providers and switch between them freely.

---

## OpenAI

OpenAI provides GPT-4o, GPT-5, GPT-5.2, and other models.

1. Go to the [OpenAI platform](https://platform.openai.com/login) and create an account (or log in).
2. Navigate to the [API Keys page](https://platform.openai.com/api-keys).
3. Click **"Create new secret key"**, give it a name (e.g., "Omega"), and click **Create**.
4. **Copy the key immediately** -- it will not be shown again.
5. **Add credits:** Go to [Settings > Billing](https://platform.openai.com/account/billing/overview) and add at least $5 in credits. This unlocks access to the best models.

**Pricing:** [openai.com/pricing](https://openai.com/pricing)

---

## Anthropic (Claude)

Anthropic provides Claude Opus, Sonnet, and Haiku models.

1. Go to the [Anthropic Console](https://console.anthropic.com/) and create an account (or log in).
2. Navigate to [Settings > API Keys](https://console.anthropic.com/settings/keys).
3. Click **"Create Key"**, give it a name, and click **Create Key**.
4. **Copy the key immediately.**
5. **Add credits:** Go to [Settings > Billing](https://console.anthropic.com/settings/billing) and add credits to your account.

**Pricing:** [anthropic.com/pricing](https://anthropic.com/pricing)

---

## Google Gemini

Google provides Gemini 2.5 Pro, Gemini 2.5 Flash, Gemini 3, and other models.

1. Go to [Google AI Studio](https://aistudio.google.com/) and sign in with your Google account.
2. Click **"Get API key"** in the top navigation, or go directly to the [API keys page](https://aistudio.google.com/apikey).
3. Click **"Create API key"** and select a Google Cloud project (or create one).
4. **Copy the key immediately.**

**Note:** Some Gemini models are available in a free tier with rate limits. For higher limits, enable billing in the [Google Cloud Console](https://console.cloud.google.com/billing).

**Pricing:** [ai.google.dev/pricing](https://ai.google.dev/pricing)

---

## Cost Considerations

- **Start small:** Most providers allow you to prepay as little as $5-10.
- **Set spending limits:** All providers offer configurable spending limits:
  - [OpenAI limits](https://platform.openai.com/account/limits)
  - [Anthropic limits](https://console.anthropic.com/settings/limits)
  - [Google Cloud billing](https://console.cloud.google.com/billing)
- **Typical usage:** A typical Omega session (10-20 exchanges) costs less than $0.50 with most models. Widget creation and segmentation tasks may cost slightly more due to longer code generation.
- **Efficient models:** For cost-conscious usage, choose "Flash" or "Mini" models which are significantly cheaper.

---

## Best Practices

- **Start with one provider** and add others later if needed.
- **Set spending limits** on your account before extensive use.
- **Use Omega's API Key Vault** to store keys securely (see [[Configure API Keys|ConfigureAPIKeys]]).
- **Treat API keys like passwords** -- do not share them or expose them in public repositories.
- **Host computer hygiene:** Ensure that the machine running Omega is secure and free of malware.
- **Regenerate keys** if you believe they have been compromised:
  [OpenAI](https://platform.openai.com/api-keys) |
  [Anthropic](https://console.anthropic.com/settings/keys) |
  [Google Gemini](https://aistudio.google.com/apikey)

---

## Next Step

Once you have your API key(s), see [[Configure API Keys|ConfigureAPIKeys]] for how to set them up in Omega.
