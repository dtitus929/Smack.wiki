**Smack** redux store shape is as follows:

```
store = {

    session: {},

    channels: {
        all_channels: {
            [channel_id]: {
                channel_data,
            },
        },

        user_channels: {
            [channel_id]: {
                channel_data,
            },
        },

        single_channel: {
            channel_data,
            members: {
                [user_id]: {
                    user_data
                }
            },
        },
    },

    messages: {
        all_messages: {
            [message_id]: {
                message_data
            }
        },

        pinned_messages: {
            [message_id]: {
                message_data
            }
        }
    },

    Reactions: {
        reactions: {
            [reaction_id]: {
                reaction_data,
            }
        },
    },

};
```