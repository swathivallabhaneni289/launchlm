# Decision log

Every meaningful technical or research decision is recorded here with its date, the options considered, and the reason, newest last.

| ID | Date | Decision |
|----|------|----------|
| D-001 | 2026-12-09 | Use only free tools, models, data and services |

---

## D-001: Use only free tools, models, data and services

- **Date:** 2026-12-09
- **Decision:** The project uses only free tools, models, datasets and services. AI tagging runs on open models on a local machine. No paid AI APIs are used.
- **Options considered:**
  1. A paid AI API. For example, Claude Haiku 5.5 costs about $0.40 per 1,000 short conversations and Claude Sonnet 5.5 about $8 per 1,000, assuming 2,500 input and 300 output tokens per conversation. Prices are from Anthropic's pricing page, checked 2026-12-09.
  2. Paid, pay-per-use hosting of open models.
  3. Free open models run locally. **Chosen.**
- **Reason:** It keeps the project's running cost at zero.
- **Trade-offs accepted:**
  - Tagging is slower than with a paid service.
  - Small local models may be less accurate than the best paid models.
  - Only models that fit in the machine's 16 GB of memory can run, roughly up to 8–14 billion parameters in 4-bit form.
- **What would change it:** If no free model reaches the needed accuracy on the 300-item gold set, any paid option needs a new decision.
