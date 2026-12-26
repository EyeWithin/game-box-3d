# Game Box 3D

[Game Box](https://eyewithin.github.io/game-box-3d/) · [Snakes & Ladders](https://eyewithin.github.io/game-box-3d/snakes-and-ladders/) · [Ludo](https://eyewithin.github.io/game-box-3d/ludo/)

## Play with friends

1. Choose a game and select **Play online** (shown as **Online** on small screens).
2. Enter a nickname and choose **Create room**. Share the invite link or the four-digit code privately.
3. Friends can open the invite or use **Join room**. Use a separate device or separate browser profile for each person. Each person gets one colour.
4. The host selects **Admit** for each friend. Check nicknames before admitting. Once everyone is connected, select **Start with 4 players**. A match can have two to four players. Seats lock when the match starts.
5. If disconnected, reopen your invitation in the same browser profile, with its site data intact. Use **Room** to view connected players or return to local play. After a win the host can offer a rematch with the same seats.
6. The host can use **Room → Close room → Close for everyone** to remove the match. Access expires 24 hours after creation. Expiration restricts access without automatically deleting the stored record.

For local games use **New game** or the plus button. Computer players and pass-and-play still work independently of the online rooms.

## Optional voice chat

After the game starts, choose **Join voice** below the die or in **Room**. Select **Turn on microphone** and allow microphone access. Each player joins independently. **Mute** stops sending audio while you can still hear friends. **Leave** stops the microphone and call without leaving the match. Rejoin voice after refreshing or losing the connection.

WebRTC sends audio directly between participants. Peers can see each other’s network addresses. There is no audio recording or camera access. Firebase handles temporary voice presence and call setup messages. A public Google STUN service helps devices find direct routes. There is no paid relay. If you see a failed connection, try **Retry**, a different Wi-Fi network or mobile data. Use **Play audio** if your browser blocks automatic playback.

## Implementation

GitHub Pages serves static game files. Room mode loads the Firebase web SDK on demand. It uses Anonymous Authentication, Realtime Database and custom [database rules](database.rules.json). No administrative keys are used in this client. The browser persists a guest identity and remembers the latest room per game.

The database stores nicknames, guest identifiers, the room type, the creation time and a compact append-only move history per round. Connection indicators use temporary presence records. Keep the code private and avoid real names or sensitive information. The rules restrict seat ownership and turn writes. Dice rolls and game logic run in clients for casual games between friends.

This deployment uses Firebase Spark. There is no paid server, Cloud Functions service, analytics SDK or billing setup.
