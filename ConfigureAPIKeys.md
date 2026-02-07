# How to Configure API Keys for Use with Omega

There are two ways to provide API keys to Omega. You can use one or both methods.

---

## Method 1: API Key Vault (Recommended)

Omega has a built-in **API Key Vault** that stores your API keys in an encrypted file on your machine. This is the recommended approach because:

- Keys are encrypted at rest using **Fernet symmetric encryption** (AES-128-CBC)
- Key derivation uses **PBKDF2-HMAC-SHA256** with 390,000 iterations
- You only need to remember a short password, not the full API key
- Each provider's key is stored separately at `~/.omega_api_keys/<Provider>.json`

### First-Time Setup

When you start Omega and no API key is found (neither in the vault nor as an environment variable), you will be prompted to enter your API key and a password to secure it:

![First-time API key dialog](images/api_key_dialog_openai_new.png)

1. **Enter your API key** in the top field.
2. **Choose a password** to encrypt and protect the key. You will need this password each time you start Omega.
3. Click **Enter** to save.

This dialog appears separately for each provider (OpenAI, Anthropic, Gemini). If you only have one provider's key, you can skip the others.

### Returning User

On subsequent launches, you will be prompted to enter your password to unlock the key:

![Returning user API key dialog](images/api_key_dialog_openai_returning.png)

- **Enter** -- unlock the key with your password
- **Continue without API key** -- skip this provider (useful if you have multiple providers configured but only want to use one)
- **Reset API Key and Password** -- clear the stored key and enter a new one

### Multi-Provider Setup

Omega prompts for each configured provider separately. You can:
- Enter keys for all three providers for maximum flexibility
- Enter a key for just one provider and skip the rest
- Add more providers later by resetting and re-entering keys

---

## Method 2: Environment Variables

If you set API keys as environment variables, Omega will detect and use them automatically without prompting for the vault.

The environment variable names are:

| Provider | Environment Variable |
|----------|---------------------|
| OpenAI | `OPENAI_API_KEY` |
| Anthropic | `ANTHROPIC_API_KEY` |
| Google Gemini | `GOOGLE_GEMINI_API_KEY` |

### Linux / macOS

Edit your shell profile (`~/.bashrc`, `~/.zshrc`, etc.):

```bash
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
export GOOGLE_GEMINI_API_KEY="AI..."
```

Then reload:
```bash
source ~/.bashrc   # or source ~/.zshrc
```

### Windows

#### Command Prompt
```cmd
setx OPENAI_API_KEY "sk-..."
setx ANTHROPIC_API_KEY "sk-ant-..."
setx GOOGLE_GEMINI_API_KEY "AI..."
```

#### PowerShell
```powershell
[System.Environment]::SetEnvironmentVariable('OPENAI_API_KEY', 'sk-...', [System.EnvironmentVariableTarget]::User)
[System.Environment]::SetEnvironmentVariable('ANTHROPIC_API_KEY', 'sk-ant-...', [System.EnvironmentVariableTarget]::User)
[System.Environment]::SetEnvironmentVariable('GOOGLE_GEMINI_API_KEY', 'AI...', [System.EnvironmentVariableTarget]::User)
```

Close and reopen your terminal after setting environment variables.

**Note:** Environment variables are not encrypted on disk. The API Key Vault is more secure for most users.

---

## Troubleshooting

### Invalid password
If you enter the wrong password, the vault will not unlock. Try again with the correct password. If you have forgotten it, click **Reset API Key and Password** to clear the stored key and start over.

### Missing key / provider not available
If Omega does not show models from a particular provider, check that:
1. The API key is correctly entered (vault) or exported (environment variable)
2. The key is valid and has not expired
3. Your account has sufficient credits

### Wrong provider
Each provider has its own key format. Make sure you are entering the right key for the right provider:
- OpenAI keys start with `sk-`
- Anthropic keys start with `sk-ant-`
- Gemini keys start with `AI`
