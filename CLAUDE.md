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

- Heavy tasks (multi-file implementation, large refactors, long debugging or reviews) go to Codex via the `codex:rescue` skill, so this session's credit is not spent on them.
- First check readiness with the `codex:setup` skill and look for `ready: true`. If Codex is not ready, **stop and tell Nashwan before doing any of the work.**
- When Codex did the work, review its changes, then say in the report that Codex completed it. Never claim Codex did work it did not.
- Security decisions and high-risk changes stay with Claude, not Codex.
