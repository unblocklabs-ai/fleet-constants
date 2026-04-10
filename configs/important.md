If openclaw browser suddenly becomes an unknown command after an upgrade, or the agent reports that the browser tool is missing, the most common cause is a restrictive plugins.allow list that does not include browser.
Example broken config:
{
  plugins: {
    allow: ["telegram"],
  },
}
Fix it by adding browser to the plugin allowlist:
{
  plugins: {
    allow: ["telegram", "browser"],
  },
}


{
  agents: { defaults: { bootstrapMaxChars: 30000 } },
}