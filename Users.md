Users are created when a student logins with CAS for the first time.

Schema
- preferred name: string
- first name: string
- last name: string
- rcs id: string
- graduation year: number
- major(s): string
- crns: array of strings

## Routes

### GET `/api/users/me`
> Get the current logged in user

**Response**
User document

---

### GET `/api/users/:userId` [❌ not yet implemented]
> Get a User with id `userId` or throws 404 if not found

**Response**
```
{
    user object
}
```