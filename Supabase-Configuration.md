# Supabase Configuration

## Preventing users without "@pausd.us" emails

Create a Postgres trigger before an auth user is created to check the email. If it ends with ```pausd.us``, then we continue. Otherwise, it fails.

https://github.com/orgs/supabase/discussions/5088

### Function Definition: handle_new_user
![image](https://github.com/gunn-elimination/elimination-2024/assets/42813970/ea44f00a-83b2-4df6-a361-17167ca0b46d)

### Trigger Definition: before_auth_user_created
![image](https://github.com/gunn-elimination/elimination-2024/assets/42813970/2739d6ea-f0b1-44b3-a5d0-e303b5e8fe0c)
