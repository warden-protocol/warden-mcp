# Warden MCP for Hermes

Connects Hermes to Warden's official MCP server at `https://tokens.wardenprotocol.org/mcp` and adds the `warden` skill, which tells the agent how to use it.

Your agent can find tokens, see what is trending, read price charts and quote swaps on Base, BNB Chain, Robinhood Chain, Arc and Solana. Once you connect your wallet in Warden, it can also read that wallet, prepare swaps for you to sign, and run swaps during a hands-free session you turn on.

## Start

1. Install and enable the plugin: `hermes plugins install warden-mcp`
2. Start a new session and ask: "Which chains does Warden support?"
3. For wallet tools, run `hermes mcp login warden` and sign in to Warden in your browser.

## Example prompts

- "What's trending on Base right now?"
- "Show the last 14 days of price history for ETH on Base."
- "How much USDC would 0.01 ETH get me on Base? Don't trade."
- "Which wallet am I using, and what are my agent permissions today?" (after sign-in)

## What to know before you install

- **Hosted server.** The plugin is configuration and one skill, with no code of its own. Every tool call goes to `tokens.wardenprotocol.org`. The tools come from that server, so the pinned commit does not cover them.
- **Real trades.** `execute_swap` sends real swaps from your wallet. It works only after you sign in and turn on a hands-free session in Warden. Without a session, `prepare_swap` returns a swap for you to review and sign.
- **Approvals.** Hermes asks you before each Warden tool runs, market lookups included. You can allow a tool once, for the session or always. In runs where nobody can answer, a tool you have not allowed is refused.
- **Keys.** The plugin holds no keys or passwords. Hermes stores the sign-in. You can end access in Warden under Portfolio > Agent access.
- **Solana.** Solana swaps run from a separate agent wallet. Fund it with SOL and the token you want to swap.
- **No swaps to other addresses.** No tool takes a destination address or raw transaction data.

[Privacy policy](https://wardenprotocol.org/privacy-policy) · [Terms](https://tokens.wardenprotocol.org/terms) · [Setup guide](https://wardenprotocol.org/mcp) · [Report an issue](https://github.com/warden-protocol/warden-mcp/issues)

Not related to the other plugins in the Hermes catalog with "warden" in their name.
