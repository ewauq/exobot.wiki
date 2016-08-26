Bienvenue sur la documentation d'ExoBot.

Pour tout ce qui concerne les données de Discord pures (nom des utilisateurs, messages, mentions, etc..), je vous invite à consulter la [documentation de Discord.io](https://izy521.gitbooks.io/discord-io/content/) directement.

Documentation disponible :

- [[Installation]]
- [[Commandes]]
- [[Formats de réponses]]
- [[Fonctions]]

## Les objets `bot` et `event` de Discord.io

Les informations des messages (utilisateur, channel, message, etc...) se trouvent dans dans l'objet `event` de l'évènement *[message](https://github.com/ewauq/exobot/blob/master/libs/events/onMessage.js)*. 

```
{ t: 'MESSAGE_CREATE',
  s: 7,
  op: 0,
  d:
   { type: 0,
     tts: false,
     timestamp: '2016-08-26T21:32:46.086000+00:00',
     pinned: false,
     nonce: '218845189349834752',
     mentions: [],
     mention_roles: [],
     mention_everyone: false,
     id: '218845218701705216',
     embeds: [],
     edited_timestamp: null,
     content: 'Je suis un message test !',
     channel_id: '218689835886444547',
     author:
      { username: 'Kazaam',
        id: '88583999793922048',
        discriminator: '9081',
        avatar: '0a784f4825e80a41f3d62bb0f1e7ce54' },
     attachments: [] } }
```


Les informations liées au Bot (nom, ID, liste des utilisateurs, etc...) sont stockée dans l'objet *[bot](https://izy521.gitbooks.io/discord-io/content/Properties.html)*.

```
DiscordClient {
  presenceStatus: 'online',
  connected: true,
  inviteURL: 'https://discordapp.com/oauth2/authorize?client_id=...&scope=bot',
  connect: [Function: bound ],
  servers:
   { '218689835886444547':
      Server {
        verification_level: 0,
        unavailable: false,
        splash: null,
        roles: [Object],
        region: 'london',
        owner_id: '88583999793922048',
        name: 'Test Dev',
        mfa_level: 0,
        members: [Object],
        member_count: 2,
        large: false,
        joined_at: '2016-08-26T11:23:32.637961+00:00',
        id: '218689835886444547',
        icon: null,
        features: [],
        emojis: [],
        default_message_notifications: 0,
        channels: [Object],
        afk_timeout: 300,
        afk_channel_id: null } },
  channels:
   { '218689835886444547':
      Channel {
        members: {},
        permissions: [Object],
        guild_id: '218689835886444547',
        type: 'text',
        topic: null,
        position: 0,
        name: 'general',
        last_message_id: '218782874600472576',
        id: '218689835886444547' },
     '218689836389892096':
      Channel {
        members: {},
        permissions: [Object],
        guild_id: '218689835886444547',
        user_limit: 0,
        type: 'voice',
        position: 0,
        name: 'General',
        id: '218689836389892096',
        bitrate: 64000 } },
  users:
   { '88583999793922048':
      User {
        username: 'Kazaam',
        id: '88583999793922048',
        discriminator: '9081',
        avatar: '0a784f4825e80a41f3d62bb0f1e7ce54',
        bot: false,
        game: null },
     '218690655080153089':
      User {
        username: 'Dumby',
        id: '218690655080153089',
        discriminator: '6712',
        bot: true,
        avatar: 'bc2b6af5a828c7475acead285515e056',
        game: null } },
  directMessages: {},
  internals:
   { oauth:
      { description: 'Test bot.',
        rpc_origins: [],
        name: 'Dumby',
        flags: 0,
        owner: [Object],
        id: '218690655080153089',
        icon: 'bc2b6af5a828c7475acead285515e056' },
     version: '2.0.1',
     settings:
      { locale: 'en-US',
        enable_tts_command: true,
        restricted_guilds: [],
        inline_embed_media: true,
        allow_email_friend_request: true,
        message_display_compact: false,
        developer_mode: false,
        convert_emoticons: true,
        guild_positions: [],
        theme: 'dark',
        friend_source_flags: [Object],
        render_embeds: true,
        show_current_game: true,
        inline_attachment_media: true },
     token: '...',
     gatewayUrl: 'wss://gateway.discord.gg/?encoding=json&v=5',
     sequence: 4,
     sessionID: 'bd5deda5d61f1fd10461c77abd82e418' },
  _events:
   { ready: [Function],
     disconnect: [Function],
     message: [Function],
     any: [Function] },
  _eventsCount: 4,
  verified: true,
  username: 'Dumby',
  mfa_enabled: true,
  id: '218690655080153089',
  email: null,
  discriminator: '6712',
  bot: true,
  avatar: 'bc2b6af5a828c7475acead285515e056' }
```

Si toutefois vous avez des questions, n'hésitez pas à ouvrir une [issue](https://github.com/ewauq/exobot/issues).