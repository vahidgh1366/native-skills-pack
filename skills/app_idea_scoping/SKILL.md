# App Idea Scoping

## From idea to scope
1. One sentence: who uses it, for what job, instead of what today.
2. User stories in priority order: 'As a resident, I send my receipt photo so accounting can approve it.' Cut anything without a named user.
3. Tier the scope: MVP (one surface, core loop only), next (second surface, admin tools), later (nice-to-have). Ship MVP before starting next.
4. Data model on one page: entities, owners, states and transitions, who may see or change each record.
5. Surfaces and parity: phone, desktop, bot, panel — state explicitly which surfaces the MVP covers and which wait.

## Risks before code
- External dependencies: payment gateway, SMS, exchange or AI APIs, platform review (app stores), Iran accessibility of every service.
- Money and identity rules: who pays whom, approval steps, duplicate/edge cases, audit trail.
- Operations: hosting, backups, updates, support load. A panel nobody maintains is a liability.

## Kill / continue test
- Define the smallest real-world test: one user, one week, one measurable outcome.
- If the MVP cannot be described on one page, it is not scoped yet.
- Record what was deliberately excluded so scope creep is visible.
