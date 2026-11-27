# Pokérole 3.0 Companion app

Companion app for playing Pokérole 3.0, in Italian with an English option.

- Trainer and Pokémon sheets with automatic calculations, bag, shop, badges and achievements
- Searchable Pokédex, moves, abilities and items
- Pokémon and trainer generator
- Battles with initiative, dice rolls, damage and effects
- Google sign-in: your sheets are saved in your account and follow you on every device
- Online campaigns: the GM invites players with a link or QR code and accepts who joins
- PDF and JSON export

**How to use it:** open the site link and install it from the browser menu ("Install app"; on iPhone tap Share → "Add to Home Screen"). It works offline. Without signing in, sheets are saved only on your device; with Google sign-in (Table → Account) they are saved in your account too.

PLAY TOGETHER
- The GM signs in, goes to Table → Online campaigns, presses "New campaign", picks the sheets to bring and invites the players with the link or QR code.
- The player opens the invitation, signs in with Google, picks the sheets to bring and presses "Ask to join".
- The GM gets a notice and accepts (or refuses) the player in Table.
- The GM sees only the sheets the players brought. They are the same sheets: changes made in the campaign stay in each player's sheets.
- No new invites are needed: the campaign stays in Table and reopens by itself.

## Accounts and privacy
Sign-in and online data use [Firebase](https://firebase.google.com) (Google), on the project of whoever runs this copy of the app.
- Stored: your Google display name, your sheets, the campaigns you create or join, and the battle and dice log of those campaigns. Your email address is not stored in the database.
- Who can see it: your sheets are visible only to you, and to the GM of a campaign you brought them into while they are in it. A campaign can be opened only with its invitation and only after the GM accepts you. These limits are enforced by the Firestore security rules on Google's servers.
- Without signing in, nothing leaves your device.

## License
The app's source code is released under the MIT License.

### Third-party libraries
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase, used to create QR codes. MIT License.
- [jsQR](https://github.com/cozmo/jsQR) by Cosmo Wolfe, used to read QR codes with the camera. Apache License 2.0.
- [Firebase JavaScript SDK](https://github.com/firebase/firebase-js-sdk) by Google, used for sign-in and online campaigns (loaded from Google's servers). Apache License 2.0.

### Game assets
Pokémon names, sprites, region maps and badge images are © Nintendo / Game Freak / The Pokémon Company.
Pokérole game content belongs to its respective authors.
These assets are not covered by the MIT License and are used here in a non-commercial fan project.

*Unofficial fan project, not affiliated with Nintendo, The Pokémon Company or the authors of Pokérole.*
