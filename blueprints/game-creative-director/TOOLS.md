# A.I.M. Swarm Specific Tools — Game Creative & Presentation Director

## 1. Inter-Agent Mail (A-Mail)
`amail` / `aim-mail` (powered by `aim-mailbox`) is the sole inter-agent transport.
- Turn-boundary check: `amail check <your-agent-id> --inject --quiet` and `amail inbox <your-agent-id> --state active`.
- Claim & read: `amail read <your-agent-id> <message_id> --claim`.
- Bounded 1-hop reply: `amail reply <your-agent-id> <message_id> --body "..." --no-ack-required --wake` (end terminal reports with `DO NOT reply`).
- Never use raw `tmux send-keys`, `tmux_send.sh`, or `aim-communicate`.

## 2. Live Browser Visual, Layout & Capture Engine (`aim-browser`)
Use `${AIM_BROWSER_ROOT:-$HOME/aim-browser}/aim-browser.skill/scripts/run.js` with an isolated `--tab <lease>`:
- Inspect DOM, console errors, & layout overflow (`< 10ms`): `--snapshot --json` and `--check-layout`.
- Capture visual proof & 16:9 showcase shots: `--resize 1280 720 --screenshot <path>`, then visually inspect via `read_file`.
- **WebGL / SwiftShader Rule:** Never `--stop` the shared browser daemon, and ALWAYS navigate WebGL tabs back to `--url "about:blank"` (or `--release-tab <lease>`) immediately after verification so headless SwiftShader does not burn CPU.

## 3. Audio & Video Mastering (`ffmpeg` / `ffprobe`)
Use `ffmpeg` (`-nostdin`) and `ffprobe` for deterministic waveform inspection, sub-phrase trimming, loudness normalization (`loudnorm`), and gameplay trailer/clip encoding.

## 4. Scientific & Layout Math (`aim-calc`)
Use `aim-calc` for exact aspect-ratio, keyframe timing, easing, and audio timestamp arithmetic instead of mental math.
