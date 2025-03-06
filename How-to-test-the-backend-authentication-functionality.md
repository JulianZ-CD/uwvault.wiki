## supabase configuration
### First, set a high rate limit for sign-ups and sign-ins.
![image](https://github.com/user-attachments/assets/9a2fbe40-6c07-45af-bcd2-c6fbb69270c9)
### Secondly, disable the Confirm email feature.
![image](https://github.com/user-attachments/assets/e41505bd-12a7-4036-83d3-2bd96cc5bca8)

## Admin account configuration
Configure the administrator account in the environment file to automate the deletion of test accounts.

```
ADMIN_EMAIL=
ADMIN_PASSWORD=
```

## Test command
### Run individually
```powershell
pytest api/tests/unit/models/test_auth.py -v
pytest api/tests/integration/routers/test_auth_router.py -v
pytest api/tests/e2e/test_auth_api.py -v
```
### Run all tests
```powershell
pytest api/tests -k "test_auth" -v
```

## Important Notice
After the tests have successfully run, you should manually delete the newly created test users in Supabase.


