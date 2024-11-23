# Use a Shared Secret Between Auth and JWT Services

To ensure the JWT Service is not compromised by fake requests, the Auth Service can include a signed payload when requesting token creation. The JWT Service verifies the signature before generating tokens.

Flow:
- User sends credentials to the Auth Service.
- Auth Service verifies credentials against its database.
- If valid, the Auth Service creates a signed payload (e.g., user_id and a timestamp) and sends it to the JWT Service.
- JWT Service verifies the signature using a shared secret and generates tokens.

Why This Works:
- The JWT Service doesn't need access to the user database.
- The signature ensures that only the trusted Auth Service can request token generation.

Example:
- Auth Service Sends:

```json
{
  "user_id": 123,
  "timestamp": 1690000000,
  "signature": "hmac-sha256-generated-signature"
}
```
JWT Service Verifies:

Recalculates the signature using the shared secret.
If valid, it generates tokens.
JWT Service Response:

json
Copy code
{
  "access_token": "abc123",
  "refresh_token": "xyz789"
}
Implementation:
Use HMAC or RSA for signing.
Store the shared secret securely in both services.