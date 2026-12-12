# 04 - Security notes

## Never commit

- API tokens (App-Token, user token, session token) and passwords
- `.env` files, database dumps, the GLPI `config/` folder
- Screenshots that show tokens, passwords, or private details

If a secret was ever pasted into a chat, a photo, or a file that left your machine, treat it as leaked and regenerate it.

## GLPI hardening checklist

- [ ] Admin password changed, strong and unique
- [ ] Default users (`post-only`, `tech`, `normal`) deleted
- [ ] `install/` folder removed
- [ ] Self-Service profile for normal users
- [ ] Server has a fixed IP (DHCP reservation)
- [ ] Weekly backup, copied to another device
- [ ] OS and PHP updates applied regularly
- [ ] HTTPS if the server is used outside a trusted lab network

## API use

- In Setup > General > API, create an API client and allow only the IP of the machine that runs the script. Do not allow whole ranges.
- Use a dedicated low-privilege GLPI user for scripts, not the admin account.
- Keep tokens in environment variables (see `.env.example`), never in the source file.
- Common errors: `ERROR_WRONG_APP_TOKEN_PARAMETER` (wrong App-Token), `ERROR_NOT_ALLOWED_IP` (client IP not in the API client), `ERROR_GLPI_LOGIN_USER_TOKEN` (wrong user token).
