# TypeScript Strict Contracts

- Turn strictness up as a ratchet: enable flags, fix, never loosen to silence errors.
- Parse, don't assert: external data enters as `unknown` and is validated at the boundary (schema parser) before it becomes a typed value.
- Model state as discriminated unions so impossible states cannot compile; handle variants exhaustively with a never check.
- Brand identifiers (UserId, OrderId) so ids cannot be swapped by accident.
- `any` is a debt marker with a comment and an owner, not a convenience.
- IPC/API contracts are shared types plus runtime validation on the receiving side; types alone do not cross a process boundary.
