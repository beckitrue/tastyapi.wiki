Welcome to the tasty-api wiki!

# Notes

Making notes for myself...

*GitHub Wiki uses `master` as the default branch and it doesn't look like you can change it. That was a fun waste of time*

## Setting the enviroment

You'll start out with a sandbox account to interact with, and at somepoint you'll work with you live account (`prod`).

- During development and testing I'm going to hardcode the 1Password references in code. That could change to a config file later, but it's not worth the effort right now.
- I do need a place to hold the value for the environment: `sbx` or `prod`. That's because this code runs a new session each time it's called. The environment value will be reset on the `tasty logout` command and it defaults to `sbx` for safety reasons.
- Switching to the `prod` environment is done on login `tasty login --prod`

## Setting account 

- Many of the API commands use the account number as an argument, so Iam making a command that you can use to set the account number once.
- The account number also needs to be stored outside the program for the same reason as the environment data.


