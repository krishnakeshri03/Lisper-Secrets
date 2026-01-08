

# Secrets API Documentation
Welcome to the Secrets API. This API allows you to manage and retrieve secrets anonymously. Please refer to the documentation below for details on how to interact with the API.

- The API is rate limited to 100 requests every 15 minutes.
- All user submitted data (including registration, tokens, usernames, passwords, secrets) are erased on a regular basis.
- This API is just for education purposes, please don't rely on it for production.
## Authentication
- Basic Authentication is required for some endpoints. Use your username and password to authenticate.
- An API Key is requred to Authorize certain endpoints. Use the API key obtained from the /generate-api-key endpoint.
- Bearer Token Authentication is required for some endpoints. Use your username and password to get a token obtained from the /get-auth-token endpoint.v
