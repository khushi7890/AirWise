# Accounts and schools

[← Back to the overview](../../README.md)

**My part:** mobile sign-up, email verification, login, profiles, account deletion, joining a school, and the sign-in checks on requests. Julia set up Firebase Authentication and built school management on the web.

## Signing up

```mermaid
sequenceDiagram
    participant U as New user
    participant App as Mobile app
    participant F as Firebase Auth
    participant API as Backend
    U->>App: Name, email, password, role, school, join code
    App->>App: Check every field
    App->>F: Create sign-in and send email
    F-->>U: Verification link
    loop Every few seconds
        App->>F: Verified yet?
    end
    U->>F: Opens the link
    App->>API: Create profile
    API->>API: Add starter modules for role
    App->>API: Join school
    App-->>U: Ready to log in
```

### Decisions along the way

- **Each field explains its own problem.** People see "Incorrect school code" beside the code, not a general error at the bottom.
- **Passwords have rules:** at least eight characters, with upper and lower case letters, a number, and a symbol.
- **No profile until the email is verified,** which keeps unfinished accounts out of the database.
- **Changing the email starts over.** If someone spots a typo while waiting, they can correct it and get a new link.
- **Details carry across screens.** Moving between welcome, sign-up, and login doesn't erase what was typed.

Testers found email verification a little annoying. We kept it, since the app shows information that belongs to a school.

## Proving who you are

In our prototype, the app told the server which user it was. That worked for a demo, but anyone who knew another person's ID could have pretended to be them.

I changed this in January. Now Firebase gives the app a signed, short-lived token. Every request includes it, and the server checks it before doing anything. The user's identity comes from the verified token and not from anything the app claims.

This created an occasional bug: valid requests were sometimes refused because the clocks on two machines disagreed slightly, so a new token looked like it came from the future. Allowing a small difference in time fixed it.

## Schools and roles

- An administrator registers a school on the web and receives a join code
- Staff enter the code to join, so strangers can't add themselves
- Members and the school are linked both ways, which makes it quick to find a person's school or a school's staff
- Administrators can promote others to administrator, or remove people

Actions such as viewing members' progress are checked on the server, so hiding a button isn't the only protection.

## Leaving

People can delete their account from the app. This runs a serious of cleanup processes through the database, removing the user object from structures it is tied to, such as its school, and lessons, tasks, and badges which have been assigned to them.

Logging out also took more care than expected. Parts of the app stay in memory for speed, and early versions could briefly show one person's tasks to the next. Logout now clears those parts as well. 
