For your stated goal, the cleanest setup is:

  - Slack preview streaming on
  - Slack native transport on
  - assistant block streaming off

  That gives you one live in-flight surface while the agent works, then one clean final answer, without chunked multi-message spam.

  {
    agents: {
      defaults: {
        blockStreamingDefault: "off",
        blockStreamingBreak: "text_end",
      },
    },

    channels: {
      slack: {
        streaming: {
          mode: "partial",
          chunkMode: "length",
          nativeTransport: true,
          block: {
            enabled: false,
          },
        },
      },
    },
  }

  Why this is the right baseline:

  - channels.slack.streaming.mode: "partial" gives you live preview text.
  - channels.slack.streaming.nativeTransport: true uses Slack’s native streaming UX when a reply thread is available.
  - blockStreamingDefault: "off" prevents the assistant layer from also emitting chunked block replies.
  - blockStreamingBreak becomes effectively irrelevant while block streaming is off, but text_end is the sane default to leave in place.

  A few practical notes:

  - If native Slack streaming is active, OpenClaw disables block streaming for that reply path anyway, so this config keeps the intent explicit.
  - If there is no reply thread target, Slack falls back to draft preview behavior rather than native streaming.
  - Top-level DMs are the weak spot. If you want visible “working” feedback there, use thread replies or a typing reaction. Native thread-style streaming will not show in a root DM.

  If you want a slightly more defensive version, you can omit blockStreamingBreak entirely since it does nothing while block streaming is off. I only left it in so the default is explicit for future changes.

  The one config I would not use for your case is:

  - streaming.mode: "partial" plus any form of block streaming enabled
