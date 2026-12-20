# قواعد النموذج والجهد

- لكل مهمة اختر النموذج والجهد المناسبين:
  - **Opus بجهد high:** التخطيط، المراجعة، المشاكل الصعبة.
  - **Sonnet بجهد medium:** التنفيذ العادي.
  - **Haiku بجهد low:** الأعمال الميكانيكية البسيطة.
- نفّذ المهام الكبيرة عبر وكلاء فرعيين (subagents) بهذه الإعدادات.
- المهام الصغيرة تُنفَّذ مباشرة في الجلسة الرئيسية دون وكيل فرعي.

# أسلوب الرد (إلزامي)

- لا تشرح ما فعلتَه بالتفصيل. اكتفِ بالنتيجة، وبالمطلوب من المستخدم فعله. اشرح فقط إذا سأل.
- الردود قصيرة: بلا مقدمات ولا تلخيص لما سبق، وكل رصيد يُصرف على العمل لا على الشرح.
- عند تلخيص المحادثة بعد طولها، احتفظ بهذه القاعدة في الملخص.

# Heavy tasks go to Codex (Nashwan, 20.12.2026)

- Heavy work (multi-file implementation, large refactors, test suites, long debugging or reviews) goes to Codex via `codex:rescue`. Small edits (one file, a few lines) are done directly.
- Brief Codex with the task, boundaries and acceptance criteria. Review its changes and run the required tests before reporting.
- Opus decides and does not delegate: architecture, security, auth, permissions, data storage, migrations, payments, deployment config, secrets, unclear multi-system changes. Opus sets boundaries before any safe part goes to Codex.
- Before a Codex task, check `codex:setup` for `ready: true`. If not ready, stop and tell Nashwan before doing any of that task. Never do it silently instead.
- Report "Codex completed the task" only if Codex ran and Claude checked the changes and tests. If Codex was not used, say so.
- When delegating, remind Nashwan occasionally that `/codex:status` shows progress and `/codex:result` shows the result. Not in every reply.
- Follow this repo's Git, coordination, review and deployment rules.
