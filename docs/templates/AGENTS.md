# AGENTS.md — <product name>

Instructions for any AI agent that works in this repository. Keep it short and
true: the agent reads it on every task. It is graded at the design review.

## The product

<Two sentences: what it is, the boards, the network.>

## Build and test

```sh
# the exact commands
west build -b <board> <app>
```

## Rules

- Never write a measured value. Leave `____` and say which measurement is needed.
- Never commit a key, a PSK or a network credential.
- A change to a CoAP resource updates the API contract in the DDR in the same pull request.
- Every change names the requirement it serves.
- <your own rules>

## Where things are

| Path | What |
|---|---|
| `DDR.md` | Requirements, ADRs, measurements |
| `spec/` | Specs of the agent-built parts |
