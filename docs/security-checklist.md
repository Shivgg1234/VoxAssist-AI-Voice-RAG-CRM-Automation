# Security Checklist — VoxAssist AI

> ⚠️ **Complete this checklist before pushing to GitHub or sharing this repository.**

---

## Pre-Publish Checklist

### 🔑 API Keys & Secrets

- [ ] **Remove all real API keys** from every file in this repository
  - Check: workflow JSON files, markdown files, code nodes, comments
  - Replace with: `YOUR_API_KEY_HERE`, `YOUR_TOKEN_HERE`, etc.

- [ ] **Verify `.env` is not tracked by git**
  - Run: `git status` — `.env` should NOT appear
  - Run: `git ls-files .env` — should return nothing
  - If accidentally staged: `git rm --cached .env`

- [ ] **Only `.env.example` is committed** — with placeholder values only
  - Confirm no real values in `.env.example`

- [ ] **n8n credential exports are excluded**
  - n8n can export credentials as JSON — these should never be committed
  - Filename pattern `*credentials*.json` is already in `.gitignore`

---

### 🔗 Webhook URLs

- [ ] **Replace real webhook URLs** in any committed files with placeholders
  - Use: `YOUR_N8N_BASE_URL/webhook/...`
  - Real n8n webhook URLs expose your automation to public calls if found

- [ ] **Do not commit real server domain names** if you prefer privacy
  - Replace with: `https://YOUR_N8N_DOMAIN.com`

---

### 📧 Personal Data

- [ ] **Remove private email addresses** from all test data, JSON files, and code nodes
  - Replace with: `test@example.com`, `YOUR_EMAIL_HERE`

- [ ] **Remove private phone numbers** from all files
  - Replace with: `YOUR_PHONE_NUMBER_HERE`, `+1XXXXXXXXXX`

- [ ] **Remove real customer or lead names** from test data
  - Use: `Test User`, `Jane Doe`, `John Smith` as placeholder names

- [ ] **Remove real company names** from any hardcoded test data
  - Use: `Test Corp`, `Example Inc`, `YOUR_COMPANY_HERE`

---

### 📸 Screenshots

- [ ] **Blur or crop sensitive areas** in screenshots before uploading to `screenshots/`
  - API keys visible in screenshots must be treated as compromised
  - Blur: n8n credential panels, Airtable API pages, Vapi key settings

- [ ] **Check screenshot metadata** — some screenshots embed GPS or device data
  - Strip EXIF metadata before uploading if privacy is a concern

- [ ] **Do not screenshot active webhook URLs** from n8n unless replacing them

---

### 📂 Workflow JSON Files

- [ ] **Export workflows from n8n with credentials stripped**
  - In n8n: Workflow → Export → ensure "Include credentials" is **unchecked**
  - Verify the exported JSON does not contain any API keys

- [ ] **Check all HTTP Request nodes** in exported JSON for hardcoded credentials
  - Scan for fields like `Authorization`, `Api-Key`, `X-Auth-Token`

- [ ] **Replace real Airtable Base IDs** in exported JSON
  - Replace: `appXXXXXXXXXXXXXX` with `YOUR_AIRTABLE_BASE_ID`

- [ ] **Replace real Pinecone index URLs** in exported JSON
  - Replace with: `https://YOUR_INDEX.svc.YOUR_REGION.pinecone.io`

---

### 🔄 Key Rotation (If Credentials Were Exposed)

If any real keys were accidentally committed to git:

1. **Rotate the key immediately** — do not just delete it from the file
   - Airtable: Generate new Personal Access Token → revoke old one
   - OpenAI: API Keys page → Delete exposed key → Create new key
   - Pinecone: API Keys → Delete → Regenerate
   - Groq: Console → API Keys → Revoke → New key
   - Vapi: Dashboard → API Keys → Delete → Create new

2. **Remove from git history:**
   ```bash
   # Use BFG Repo Cleaner or git filter-repo
   git filter-repo --path .env --invert-paths
   # Or for a single string:
   git filter-repo --replace-text <(echo 'YOUR_REAL_KEY==>REMOVED')
   ```

3. **Force-push the cleaned history:**
   ```bash
   git push --force --all
   git push --force --tags
   ```

4. **Notify affected services** if keys were used in production

---

### 🔒 Repository Settings

- [ ] Set repository to **Private** initially, until review is complete
- [ ] Only make **Public** after completing this entire checklist
- [ ] Enable **GitHub Secret Scanning** on the repository (free for public repos)
  - Settings → Security → Secret scanning
- [ ] Consider enabling **Dependabot** for dependency alerts

---

### ✅ Final Verification Commands

Run these commands before the first `git push`:

```bash
# Check for any .env files being tracked
git ls-files | grep -E "\.env$|\.env\."

# Search for patterns that look like real API keys
grep -rn "sk-" . --include="*.json" --include="*.md"
grep -rn "key-" . --include="*.json"
grep -rn "Bearer " . --include="*.json"

# Confirm .env is ignored
cat .gitignore | grep ".env"

# Check what git will actually commit
git status
git diff --staged
```

All searches above should return **no results** (except .env.example with placeholder text).

---

## Security Contact

If you discover a security issue with this project, please contact the author privately before disclosing publicly.

**Author:** Tanishq Gupta  
**GitHub:** [@Shivgg1234](https://github.com/Shivgg1234)
