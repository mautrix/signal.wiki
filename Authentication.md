## Logging in
0. Open a private chat with the bridge bot. Usually `@signalbot:your.server`

### Linking as secondary device
1. Go to "Linked Devices" in the Signal app settings and add a new device.
2. Send `link` to the bridge bot.
3. Scan the QR code the bridge sends you.

### Registering as the primary device
1. Send `register <phone>` to the bridge bot. The phone should be in international format with no spaces.
2. Once you get the SMS verification code, send it to the bridge.

Sometimes Signal requires solving a CAPTCHA when registering, but this is currently not supported by the bridge.

#### Notes for registering as primary device
The bridge currently doesn't support many advanced features like joining groups, but you can still use the raw signald API for those. The API is documented in [docs.signald.org](https://docs.signald.org/) and in the [signald readme](https://gitlab.com/signald/signald)

Being in new groups requires a Signal profile, you can set one with `raw v1.set_profile {"name": "Your Name"}`.

* Joining groups should work simply with `raw v1.join_group {"uri": "https://signal.group/#randomid"}`.
* Accepting invites is a bit more complicated:
  1. Make sure you have a Signal profile set as above, then find your UUID with `raw v0.list_accounts {}`.
  2. List your invites with `raw --user v0.list_groups {}`. If your UUID appears in the `pending` list, you will need to accept the invite. If the list is empty, try `raw --user v0.sync_groups {}` first.
  3. Accept invites one-by-one with `raw v1.accept_invitation {"groupID": "abc123deadbeefcafebabeface="}`.

After joining groups or accepting invites manually, you can either wait for a message to come in or restart the bridge to have it create portals.

You may want to run `sync --profiles` at some point to sync Signal profile names. In the future, profile names will be updated automatically.

## Double puppeting

**N.B.** Currently only users on the same homeserver as the bridge can log in with their Matrix account.

You can replace the Matrix puppet of your Signal account with your Matrix account. When you do so, messages that you send from other Signal clients will be sent from your Matrix account instead of the default puppet user.

Also, until [matrix-org/synapse#2954](https://github.com/matrix-org/synapse/issues/2954) is fixed, it is the only way to enable bridging of ephemeral events, such as presence, typing notifications and read receipts.

As with the Signal login, you must do this in a private chat with the bridge bot.

1. Log in with `login-matrix <access token>`
2. After logging in, the default Matrix puppet of your Signal account should leave rooms and your account should join all rooms the puppet was in automatically.
