# Scalability:
- Stateless
- Only need client access token per GET
- Pages generally require two GETs: Page/layout GET + page/data GET

# Customizability:
- Config file for basic server config
- /custom/ branch for user-customizable content, such as main (services) page
- Upload-able files (profile images) need input validation on whether user can see user to access file (therefore, can't be in "/custom" path, needs one more separate routing process).
- Final routing process: Fixed links ==> upload-able links ==> custom links ==> 404

# Security (Login/cookies/authorization):
- Auto-login by cookie token, scalable and compatible
- Multiple devices can log in per user
- User can log out of all devices, deleting the token from the DB, forcing all devices to be logged out
- User ID, password, token checking all to be handled by dedicated object to ensure isolation
- Passwords mustn't be logged
- Input validation on text input: manual whitelist instead of scriptable blacklist for now
