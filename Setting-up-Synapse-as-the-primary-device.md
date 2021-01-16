1. Install `signald` and `mautrix-signal` as per the instructions [here](https://github.com/tulir/mautrix-signal/wiki)
2. Disable PIN on the Signal app on the phone.
3. Log out of the Signal app on the phone and remove your account.
4. Create a room in Matrix and invite the Signal bot.  This will be your "Signal Management" room.
5. In the Signal Management room run,
   1. `register +1234567890` to register the bot as the primary Signal device (where `+1234567890` is your phone number)
   2. Input the verification code sent to your phone.
      1. If there are problems type, `cancel` to abort the verification and it will exit verification mode.
   3. `raw --user refresh_account {}`
   4. `raw --user sync_groups {}`
   5. `raw list_accounts {}` to show your account and UUID.
   6. `raw --user list_groups {}` to list the groups you are a member of and their group IDs.
   7. If your UUID appears in the `pending` list, you will need to accept the invite.
      1. `raw accept_invitation { "account": "+1234567890", "groupID": "abc123deadbeefcafebabeface=" }` 
      1. Repeat for each group
   8. Restart `signald`.
   9. Restart `mautrix-signal`.
   10. You should now receive room invites for each of the groups you joined.

Signal users show as phone numbers in the rooms.  You can "fix" this by performing:
1. Visit the profile of the phone number user.
2. Copy the Matrix ID of that user.  It should look like, `@signal_<UUID>:matrix.org`.
3. Run, `!signal set-displayname First Last (Signal) @signal_<UUID>:matrix.org` to rename the user to "First Last (Signal)".  This is just an example.
4. Repeat for each phone number/user.