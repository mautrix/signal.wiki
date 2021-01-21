1. Install `signald` and `mautrix-signal` as per the instructions [here](https://github.com/tulir/mautrix-signal/wiki)
2. Disable PIN on the Signal app on the phone.
3. Log out of the Signal app on the phone and remove your account.
4. Create a room in Matrix and invite the Signal bot.  This will be your "Signal Management" room.
5. In the Signal Management room run,
   1. `register +1234567890` to register the bot as the primary Signal device (where `+1234567890` is your phone number)
   2. Input the verification code sent to your phone.
      1. If there are problems type, `cancel` to abort the verification and it will exit verification mode.
   3. `raw set_profile { "account": "+1234567890", "name": "Your Name", "version": "v1" }`
   4. `raw --user refresh_account {}`
   5. `raw --user sync_groups {}`
   6. `raw list_accounts {}` to show your account and UUID.
   7. `raw --user list_groups {}` to list the groups you are a member of and their group IDs.
   8. If your UUID appears in the `pending` list, you will need to accept the invite.
      1. `raw accept_invitation { "account": "+1234567890", "groupID": "abc123deadbeefcafebabeface=", "version": "v1 }`
         You should see a JSON object returned containing the newly updated group status.  If you get an empty response, ensure you've run the `raw set_profile { ... }` command from above.  
      2. Repeat for each group
   9. Restart `signald`.
   10. Restart `mautrix-signal`.
   11. You should now receive Matrix room invites for each of the Signal groups you joined.

Signal users show as phone numbers in the rooms.  You can "fix" this by performing:
1. Visit the profile of the phone number user.
2. Copy the Matrix ID of that user.  It should look like, `@signal_<UUID>:matrix.org`.
3. Run, `!signal set-displayname First Last (Signal) @signal_<UUID>:matrix.org` to rename the user to "First Last (Signal)".  This is just an example.
4. Repeat for each phone number/user.