## Troubleshooting

### Issues with the API Key

#### Expired API Key
If your API Key has expired, QAstronaut won't be able to create tests in Postman. To resolve this issue:

1. Generate a new API Key in Postman.
2. Update the `api_key.json` file in the `config/` directory with the new API Key.

#### Deleted API Key
If the saved API Key has been deleted, QAstronaut won't be able to access Postman. To fix this:

1. Generate a new API Key in Postman.
2. Update the `api_key.json` file in the `config/` directory with the new API Key.

### Status Code Errors When Creating Requests, Folders our Collections

#### Status Code 403 (Forbidden)
This error can occur if you have exceeded the free API call limits on Postman. To resolve this:

1. Upgrade your Postman account to a plan with higher limits.
2. Check your usage limits with the [Postman resource usage page](https://learning.postman.com/docs/developer/postman-api/postman-api-rate-limits/).

#### Status Code 404 (Not Found)
This error indicates no internet connection. To resolve this:

1. Check your internet connection to ensure it is working properly.
2. Try again after restoring the connection.

---

If you encounter other issues or need additional help, don't hesitate to report the problem by creating an issue in our [GitHub Issues](https://github.com/QAstronaut/qastronaut/issues) page. This will help us improve QAstronaut and assist you better.