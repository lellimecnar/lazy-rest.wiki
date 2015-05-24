1. Create user:
  * `POST /api/users`
    * `username`
    * `password`
1. Create a client:
  * `POST /api/clients`
    * `name`
  * Use Basic Authentication with your `username` and `password` from previous step
  * Take note of `id` and `secret`
1. Get transaction data:
  * `GET /api/authorize?...`
    * `client_id=...` (`id` from previous step)
    * `response_type=code`
    * `redirect_uri=http://localhost:8080/api/callback`
  * Take note of `transactionId`
1. Get code:
  * `POST /api/authorize`
    * `transaction_id` (`transactionId` from previous step)
  * Take note of `code`
1. Get access token:
  * `POST /api/token`
    * `code` (`code` from previous step)
    * `grant_type=authorization_code`
    * `redirect_uri=http://localhost:8080`
  * Use Basic Authentication, using the client id and client secret from step 2
  * Take note of `access_token.value`
1. Use protected API:
  * Set headers:
    * `Authorization: Bearer <access_token>`
  * Access to protected endpoints is now granted!
