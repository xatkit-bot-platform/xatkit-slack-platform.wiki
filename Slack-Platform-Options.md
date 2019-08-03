These options allow to customize the underlying Slack platform.

| Key                                  | Values                                                       | Description                                                  | Constraint                 |
| ------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------- |
| `xatkit.slack.token` | String | The Slack API token to use to receive and send messages. | Mandatory |
| `xatkit.slack.ignore_fallback_on_group_channels` | Boolean | Allows to disable actions related to fallback intents in group channels. | Optional (Default `false`) |