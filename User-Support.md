Some user support tips and tricks.

# Manually resetting a user's password

It happens that there can be bugs in the password reset flow. In such a case we need to manually update a password.

The easiest way to do this is to:
1. Come up with a random temporary password for the user
2. Use a tool like https://bcrypt.online/ to turn this temp password into an encryted hash
3. `UPDATE user SET password=<hashed value> WHERE username=<email>; ` to update the password
4. Confirm that a user has correctly updated, as the user might not have used the same email address to request help
5. Let the user know, including how to change their password to something more secure.
