# How to Configure API Keys for Use with Omega

There are two ways to provide API keys to Omega. You can use one or both methods.

---

## Method 1: API Key Vault (Recommended)

Omega has a built-in **API Key Vault** that stores your API keys in an encrypted file on your machine. This is the recommended approach because:

- Keys are encrypted at rest using **Fernet symmetric encryption** (AES-128-CBC)
- Key derivation uses **PBKDF2-HMAC-SHA256** with 390,000 iterations
- You only need to remember a short password, not the full API key
- Each provider's key is stored separately at `~/.omega_api_keys/<Provider>.json`

### When Are You Prompted?

API key dialogs appear when the Omega plugin widget loads in napari (before you click "Start"). Omega prompts for **all three providers in sequence** (OpenAI, then Anthropic, then Gemini). For each provider, what you see depends on whether a key is already stored in the vault.

If the corresponding environment variable is already set (e.g., `OPENAI_API_KEY`), that provider is skipped entirely -- no dialog appears.

### First-Time Setup (No Key in Vault)

When no key exists in the vault for a provider, you will be prompted to enter your API key and a password to secure it:

![First-time API key dialog](images/api_key_dialog_openai_new.png)

1. **Enter your API key** in the top field.
2. **Choose a password** to encrypt and protect the key. You will need this password each time you start Omega.
3. Click **Enter** to save.

**Important:** In this first-time mode there is no "skip" button. You must enter a key and password for each provider that appears. If you only have one provider's key, enter it when that provider's dialog appears. For providers you don't have, simply close the dialog window (click the X). On the next launch, those providers will show the returning-user dialog where you *can* skip.

**Tip:** The easiest approach for single-provider users is to set your key as an environment variable (see Method 2 below) -- then no dialog appears at all.

### Returning User (Key Already in Vault)

On subsequent launches, if a key already exists in the vault for a provider, you will see:

![Returning user API key dialog](images/api_key_dialog_openai_returning.png)

- **Enter** -- type your password and click to unlock the key
- **Continue without API key** -- skip this provider for this session (useful if you have multiple providers configured but only want to use one right now)
- **Reset API Key and Password** -- delete the stored key and enter a new one (switches to the first-time dialog)

### Multi-Provider Setup

Omega prompts for each provider separately, in order: OpenAI, Anthropic, Gemini. You can:
- Enter keys for all three providers for maximum flexibility
- Enter a key for one or two providers and skip the rest on subsequent launches (using "Continue without API key")
- Each provider has its own independent password -- you can use different passwords for each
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
