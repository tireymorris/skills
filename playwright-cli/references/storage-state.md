# Storage state

## Save and restore

```bash
playwright-cli state-save                    # storage-state-{timestamp}.json
playwright-cli state-save my-auth-state.json
playwright-cli state-load my-auth-state.json
playwright-cli open https://example.com      # reload to apply cookies
```

File format:

```json
{
  "cookies": [
    {
      "name": "session_id",
      "value": "abc123",
      "domain": "example.com",
      "path": "/",
      "expires": 1893456000,
      "httpOnly": true,
      "secure": true,
      "sameSite": "Lax"
    }
  ],
  "origins": [
    {
      "origin": "https://example.com",
      "localStorage": [
        { "name": "theme", "value": "dark" },
        { "name": "user_id", "value": "12345" }
      ]
    }
  ]
}
```

## Cookies

```bash
playwright-cli cookie-list
playwright-cli cookie-list --domain=example.com
playwright-cli cookie-list --path=/api
playwright-cli cookie-get session_id
playwright-cli cookie-set session abc123
playwright-cli cookie-set session abc123 --domain=example.com --path=/ --httpOnly --secure --sameSite=Lax
playwright-cli cookie-set remember_me token123 --expires=1893456000
playwright-cli cookie-delete session_id
playwright-cli cookie-delete session_id --domain=example.com   # other domains keep theirs
playwright-cli cookie-clear
```

Several cookies at once:

```bash
playwright-cli run-code "async page => {
  await page.context().addCookies([
    { name: 'session_id', value: 'sess_abc123', domain: 'example.com', path: '/', httpOnly: true },
    { name: 'preferences', value: JSON.stringify({ theme: 'dark' }), domain: 'example.com', path: '/' }
  ]);
}"
```

## localStorage / sessionStorage

```bash
playwright-cli localstorage-list
playwright-cli localstorage-get token
playwright-cli localstorage-set theme dark
playwright-cli localstorage-set user_settings '{"theme":"dark","language":"en"}'
playwright-cli localstorage-delete token
playwright-cli localstorage-clear

playwright-cli sessionstorage-list
playwright-cli sessionstorage-get form_data
playwright-cli sessionstorage-set step 3
playwright-cli sessionstorage-delete step
playwright-cli sessionstorage-clear
```

Several values at once:

```bash
playwright-cli run-code "async page => {
  await page.evaluate(() => {
    localStorage.setItem('token', 'jwt_abc123');
    localStorage.setItem('user_id', '12345');
    localStorage.setItem('expires_at', Date.now() + 3600000);
  });
}"
```

## IndexedDB

```bash
playwright-cli run-code "async page => {
  return await page.evaluate(async () => await indexedDB.databases());
}"
playwright-cli run-code "async page => {
  await page.evaluate(() => { indexedDB.deleteDatabase('myDatabase'); });
}"
```

## Reuse auth

```bash
playwright-cli open https://app.example.com/login
playwright-cli snapshot
playwright-cli fill e1 "user@example.com"
playwright-cli fill e2 "password123"
playwright-cli click e3
playwright-cli state-save auth.json
# later
playwright-cli state-load auth.json
playwright-cli open https://app.example.com/dashboard   # already logged in
```

Seed state with `eval`:

```bash
playwright-cli eval "() => { document.cookie = 'session=abc123'; localStorage.setItem('user', 'john'); }"
```

## Security

- Never commit state files containing auth tokens.
- Add `*.auth-state.json` to `.gitignore`.
- Delete state files after automation completes.
- Use environment variables for sensitive data.
- Default in-memory sessions are safer for sensitive operations.
