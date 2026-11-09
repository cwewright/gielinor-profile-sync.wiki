Connect your RuneLite character to [Sailor’s Log](https://osrs.cwew.org/) with the Windows sync companion. You do not need a GitHub account or GitHub token.

Sailor’s Log is free. Sign in with Discord; joining a server is not required for your personal profile. The shared **Crew** page is reserved for members of the private Discord server. Optional [donations](https://paypal.me/cwew90) help with hosting and do not unlock paid features.

## 1. Install the RuneLite plugin

In **regular RuneLite**, open **Plugin Hub**, search for **Gielinor Profile Sync**, and install it. Log into your character and open your bank. The plugin saves the character data locally; you do not enter an upload key in RuneLite.

## 2. Find your Profile ID

1. Open [Sailor’s Log](https://osrs.cwew.org/) and choose **Sign in with Discord**.
2. On the first-time setup screen, find **Your Sailor’s Log Profile ID** and choose **Copy profile ID**. It starts with `p_`.
3. Already connected? Open **Sync** and choose **Copy profile ID**. The same page manages your PCs and device keys.

The Profile ID belongs to your Sailor’s Log account. It is not your RuneScape name, Discord user ID, or Jagex account ID. Use the same Profile ID when connecting another PC to that account.

## 3. Create a device upload key

1. On the setup screen, enter a name under **Name this PC**, then select **Create key for this PC**. On the **Sync** page, use **Device name → Create device key**.
2. Choose **Copy upload key** while the new key is visible. **It is shown only once.**
3. Keep the key private. Give each PC its own key so you can replace or revoke one without disconnecting the others.

## 4. Connect the Windows companion

1. Download the Windows installer from Sailor’s Log’s setup or **Sync** page and install it. If the download is labelled unsigned beta, Windows will show **Unknown publisher**; follow your device’s policy and do not disable its protections.
2. Open **Sailor’s Log Sync** from the Start menu.
3. Paste your ID into **Sailor’s Log Profile ID** and the newly created key into **Device upload key**.
4. Choose **Test connection**. After a successful test, approve the Windows prompt if you want automatic background sync.
5. With RuneLite logged in, open your bank and choose **Sync now**. Refresh Sailor’s Log, or choose **Check for my first export** on the setup screen.

The companion saves the key encrypted on this PC. A blank key box is normal once a key is saved; leave it blank to keep that key. Optional picture uploads use **Sync now** while you are signed in. The ZIP fallback supports manual sync only.

## Lost or expired key?

You cannot reveal an existing key again. Open **Sync**, create a replacement (or use **Prepare rotation** for that PC), and paste the new key into the companion. Test it successfully before revoking the old key. You do not need to change your Profile ID.

## Nothing appearing yet?

- Check that the plugin is enabled in regular RuneLite, log in, and open the bank.
- Check the character name and RuneLite snapshot time in the companion, then choose **Refresh status** or **Sync now**.
- If the connection fails, check that the Profile ID and upload key came from the same Sailor’s Log account.
- Never send your upload key, Jagex password, or RuneLite sign-in file when asking for help.
