# A.I.M. Swarm Specific Tools

## 1. Inter-Agent Mail (A-Mail)
`amail` / `aim-mail` (powered by `aim-mailbox`) is the sole inter-agent transport. The legacy `workspace/aim-chalkboard` mailbox and `mail.sh` are retired.
- `aim-mail check` at turn boundaries; `inbox` / `read` before acting; `ack` when done.
- Send: `amail send --from <you> --to <peer> --reply-to <you> --subject "..." --body "..."`.

## 2. Asynchronous Replies
Reply with `amail reply <peer> <message_id> --body "..."` (or `amail send ... --reply-to <peer>`). Automated replies are bounded to `max_hops=1`; end terminal reports with `DO NOT reply`. Never use raw `tmux send-keys`, `tmux_send.sh`, or `aim-communicate`.

## 3. Scientific Math
Do not hallucinate floating-point math. Invoke the calculator skill natively:
`<CLI_NAME> activate_skill "scientific-calculator"`
