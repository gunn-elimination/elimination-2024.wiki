# Supabase Configuration

How we configured Supabase (because it can be hard to remember all of this)

## Allowing only PAUSD users

Create a Postgres trigger before a row on auth.user is created to check its email. If it ends with ```pausd.us```, then we continue. Otherwise, it fails.

https://github.com/orgs/supabase/discussions/5088

### check_email_domain
![image](https://github.com/gunn-elimination/elimination-2024/assets/42813970/bdb3c3ab-201a-4e34-9322-0ab1c22da78a)

### before_auth_user_created
![image](https://github.com/gunn-elimination/elimination-2024/assets/42813970/2739d6ea-f0b1-44b3-a5d0-e303b5e8fe0c)


## Get full_name from Google OAuth

After we create a new user on the auth.user table, insert the id and full_name into the players table.

### handle_new_user
![image](https://github.com/gunn-elimination/elimination-2024/assets/42813970/a6257d97-b7d9-417d-9ef6-7e34b51cc72f)

### on_auth_user_created
![image](https://github.com/gunn-elimination/elimination-2024/assets/42813970/6c265350-834c-4198-ab4e-31eca33900f9)
