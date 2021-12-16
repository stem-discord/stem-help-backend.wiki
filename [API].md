
# Login

Idk someone clean this up later

```
interface User {
    name: string,
    email: string,
    password: string // bcrypt hash
    ...
}

--------------------------

POST /auth/login

data: {
    email: string,
    password: string
}

response: {
    access_token: string,
    refresh_token: string,
    user: User
}

--------------------------

POST /auth/register

data: {
    name: string,
    email: string,
    password: string
}

response: {
    access_token: string,
    refresh_token: string,
    user: User
}

--------------------------

POST /auth/refresh

data: {
    refresh_token: string
}

response: {
    access_token: string
}
```
