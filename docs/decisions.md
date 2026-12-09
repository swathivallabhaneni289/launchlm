# Decision log

Every meaningful technical or research decision is recorded here with its date, the options considered, and the reason, newest last. Items marked **Still open** are settled in a later entry before the step that uses them. Data and tagging rules, and the pilot's projection method, are settled before the pilot. Analysis rules are settled before the full tagging run.

| ID | Date | Decision |
|----|------|----------|
| D-001 | 2026-12-09 | Use only free tools, models, data and services |
| D-002 | 2026-12-09 | Hypotheses and analysis rules, fixed before the study's data is sampled or tagged |
| D-003 | 2026-12-09 | How a "fixed" problem is coded |
| D-004 | 2026-12-09 | Tagging schema changes needed by the hypotheses |
| D-005 | 2026-12-09 | Gold set design and the pilot's go/no-go rule |
| D-006 | 2026-12-09 | Data scope for version 1 |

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
- **What would change it:** If no free model is accurate enough when checked against the hand-labelled gold set (D-005), any paid option needs a new decision.

---

## D-002: Hypotheses and analysis rules, fixed before the study's data is sampled or tagged

- **Date:** 2026-12-09
- **How this was fixed:**
  - Written before any conversation was sampled, tagged or labelled for the study, from published studies and dataset documentation.
  - Feasibility research ran simple text patterns over samples of WildChat. The samples were about 18,500 conversations from before September 2024, 2,400 later ones, and 4,772 English conversations from CodeChat-V2.0, a public subset of WildChat.
    - The patterns counted coding conversations, conversation lengths, statements about coding experience, and problem reports followed by another user message.
    - A crude pattern split the 64 conversations with such a report into vague and specific (31 vs 33).
    - The later sample was checked for repeated templates.
  - Whether any problem was fixed was not examined.
- **Definitions used below:**
  - *Build conversation:* the user is trying to create working software (an app, website, script, automation, game, bot or tool), not just asking a trivia or explanation question.
  - *Problem moment:* a user message reporting an issue, the AI's next reply, and the user's following message if there is one. Moments with no following user message are kept and coded `ended` (D-003).
  - *Non-developer rating:* every build conversation gets a `non_dev_confidence` rating of `high`, `medium` or `low`. The rating says how clearly the user shows no or low coding experience, judged only from the cues in D-004. *Likely non-developers* are those rated `high` or `medium`.
  - *Build stage:* 0 never got usable code; 1 got code, with no sign it ran; 2 tried it and hit errors; 3 some part works; 4 the user confirms it works for their goal.
  - *Prime (′):* marks an exploratory or descriptive question, not a main test.
- **Decision, main tests (confirmatory):**
  - **H1a.** Among problem moments where the user reports a visible error, reports that include the error's actual text are followed by a fixed problem more often than reports that only mention the error. The test compares `error_text` true with false among moments with `error_visible` = yes (D-004).
  - **H1b.** Problem reports that say what the user did or was doing when the problem happened are followed by a fixed problem more often than reports that do not. The test compares `actions_described` true with false among all problem moments.
  - Both run on build conversations from all users.
  - An exploratory side comparison asks whether the gap differs between likely non-developers and everyone else.
- **Decision, exploratory and descriptive questions:**
  - **H2′ (exploratory).** Among build conversations from all users with at least 5 user messages: asking for one piece at a time within the first 5 messages goes with reaching a later build stage by the 5th user message. Compared within each project-complexity level.
  - **H3′ (exploratory).** Among the same conversations: a first message that states a clear goal and shares context goes with reaching a later build stage by the 5th user message, within each complexity level.
  - **H4′ (exploratory or descriptive).** A comparison of likely non-developers with developers.
    - Its wording, scope and comparison dataset are not yet decided.
    - A later entry fixes them before any developer data is downloaded and before any comparison with developers is computed.
  - **The 5-message window.** It is fixed now.
    - The pilot checks it from conversation lengths only, never outcomes. If fewer than 300 build conversations are projected to reach 5 user messages, the window becomes 4.
    - The final window is logged here before the full tagging run.
- **Analysis rules for H1a and H1b:**
  - **Fix outcome.** Judged from the user's following message (D-003).
  - **Fix rate.** The moments coded fixed, divided by the moments coded fixed or not fixed.
    - Moments coded `unclear` or `ended` are left out.
    - A sensitivity check counts both as not fixed.
  - **Two main tests, with Holm's correction.** The smaller p-value must be below .025. If it is, the other must be below .05. A hypothesis is supported only if its gap is also in the predicted direction.
  - **Clustered intervals.** 95% confidence intervals allow for several moments from the same conversation.
  - **Correcting the AI tags.** The local model's tags are corrected with a hand-labelled gold set, using prediction-powered inference (PPI++).
    - This matters because, in our own calculation, uncorrected tags would make a real 10-point gap look like about 4-8 points.
    - That calculation assumes the model is 85-95% accurate on report type and 80-95% accurate on fix outcome, with random errors.
  - **Secondary comparisons (exploratory).** Each uses the same correction and clustered intervals:
    - the combined habit `error_detail` (error text and/or what the user did) vs neither;
    - reports that describe what happened vs what was expected (`observed_vs_expected`);
    - vague vs detailed reports;
    - reports that share context (`context_shared`) vs not.
- **Analysis rules for H2′ and H3′:**
  - First compare the share of conversations that reach stage 3 or higher by the 5th user message.
  - Then fit a logistic regression for that outcome, controlling for complexity, and for dataset if more than one dataset enters these analyses.
  - Conversation length is handled by the fixed window, not as a control. Working in small steps makes conversations longer, so controlling for length could hide a real effect.
  - Report effect sizes with confidence intervals.
- **Reporting rules:**
  - H1a and H1b are the only main tests. Everything else is labelled exploratory or descriptive.
  - Every hypothesis is reported, including unsupported ones.
  - Results are associations, not proof of cause.
  - Any change to a definition or metric after data is seen is logged here.
  - The study aims to analyse 2,000+ build conversations from all users, with every problem moment in them tagged. It reports the size of the non-developer subset.
- **Limitations stated now:**
  - Some measurement error remains after correction.
  - WildChat is skewed towards highly proficient, heavy ("power") users (Hicke & Tomlinson 2026), so non-developers may be under-represented.
  - Conversations from the same user cannot be linked, so intervals may be somewhat too narrow.
  - H1a uses only moments with a visible error, so it can detect only larger gaps than H1b.
  - Fix outcomes are judged only from the user's next message.
- **Still open:**
  - whether fixing code the user already has (for example, "my script throws this error") counts as a build conversation;
  - whether p-values are one- or two-sided, and the exact test statistic;
  - which conversations form the comparison groups for H2′ and H3′;
  - what counts as "detailed" in the vague-vs-detailed comparison.
- **Options considered:**
  1. One main test of a combined "detailed report" habit (error text and/or what the user did). Rejected, because the evidence differs for the two parts. Khatib et al. (2026, preprint) studied autonomous coding agents working from GitHub bug reports.
     - They found no detectable link between a report containing an error message and agent success (odds ratio 1.12, 95% CI 0.59-2.16). The interval is wide, and the authors say it does not show such details are unhelpful.
     - In the same study's small controlled test (sets of 12-26 issues), removing steps to reproduce, observed behaviour or expected behaviour cut the agents' solve rate by 19-42 points.
     - Combining the parts could therefore hide a real effect or a real null.
  2. Main tests among likely non-developers only. Rejected: explicit statements of coding experience were rare in feasibility samples, so the test would be underpowered. Non-developers become a side comparison.
  3. Two main tests across all users, with non-developers as a side comparison. **Chosen.**
- **Reason:**
  - Testing the two parts of a detailed report separately follows the published evidence.
  - Testing across all users gives the largest pool of problem moments, so the smallest gap the tests can detect depends mainly on the hand-labelled gold set (D-005), not on the pool.
  - Fixing all of this before the study's data is sampled or tagged keeps the results honest.

---

## D-003: How a "fixed" problem is coded

- **Date:** 2026-12-09
- **Decision:** whether the AI's reply fixed the reported problem is judged from the user's following message. Each problem moment gets one of these values:
  - `yes`: the user confirms the reported problem is fixed.
  - `progressed`: the reported problem is gone, but a different, new error appears. For example, "No module named flask" is fixed and the user now sees "Template not found".
  - `moved_on`: the user moves on to the next request for the same project without saying whether it worked.
  - `no`: the same problem remains.
  - `unclear`: the next message gives no basis to judge. This includes a switch to an unrelated topic.
  - `ended`: there is no following user message. Code computes this value; the model does not tag it.
- **In the main tests:**
  - `yes`, `progressed` and `moved_on` count as fixed;
  - `no` counts as not fixed;
  - `unclear` and `ended` are left out (D-002).
- **Sensitivity checks:**
  1. `progressed` counted as not fixed.
  2. `moved_on` counted as not fixed.
  3. `moved_on` left out.
  4. `unclear` and `ended` counted as not fixed.
- **Also reported:** for each report type, how often the next message explicitly confirms the fix (`yes`).
- **Before this decision,** `resolved_next_turn` took only `yes`, `no` and `unclear`, and any new error counted as `no`.
- **Still open:**
  - how to code a moment where the AI's reply asks for more information instead of attempting a fix;
  - which value applies when a message fits two, for example a confirmation plus a new request;
  - whether `progressed` also covers a new problem that is not an error message.
- **Options considered:**
  1. Count only an explicit "it works" as fixed. Rejected as the main rule.
     - People who write detailed reports may also confirm fixes more often, which would favour H1 for the wrong reason.
     - Hitzig et al. (2026) note that their own verified-success measure rests partly on explicit confirmation in the transcript.
  2. Count a different, new error as not fixed. Rejected as the main rule: the reported problem was fixed, and counting it as not fixed would penalise exactly the targeted fixes H1a is about. It is kept as a sensitivity check.
  3. The coding above. **Chosen.**
- **Reason:** It measures whether the reported problem was fixed, not whether the user said so. The sensitivity checks show how much the results depend on these choices.

---

## D-004: Tagging schema changes needed by the hypotheses

- **Date:** 2026-12-09
- **Decision:**
  - **Error detail.** The combined habit `error_detail` (error text and/or what the user did) is split into two habits:
    - `error_text`: when reporting a problem, the user includes the actual error message or output text, pasted or closely copied.
    - `actions_described`: when reporting a problem, the user says what they did or were doing when it happened.
    - `error_detail` stays as a derived field, true if either is present, so the combined habit can still be reported.
  - **Visible errors.** `error_visible` (yes/no) is added to each problem moment: the report shows or mentions an error message, pasted or not. H1a uses only these moments.
  - **Vague reports.** `vague_report` cannot be tagged together with `error_text`, `actions_described` or `observed_vs_expected`. Validation rejects such output.
  - **Non-developer rating.** `non_dev_confidence` is judged only from these cues, never from how detailed the user's problem reports are:
    - statements such as "I don't know how to code" or "I'm not a programmer";
    - asking for beginner-level explanations;
    - being unable to run or place code without step-by-step help;
    - describing a non-technical job.

    This keeps the non-developer comparisons from being circular.
  - **Stage timing.** `stage_first_turn` records, for each build stage reached, the user message number where it was first reached. The 5-message window in D-002 needs it.
  - **Fix values.** `resolved_next_turn` takes the values in D-003.
  - **Population.** Build conversations from all users are tagged, each with `non_dev_confidence`. Before this decision, only non-developers' conversations were to be kept.
- **Still open:**
  - whether, for H1a, `error_text` covers pasted output other than the error message itself;
  - how the three `non_dev_confidence` levels are defined;
  - whether a stage first shown in the AI's reply to user message k counts as reached at message k.
- **Options considered:**
  - Keep the combined `error_detail` habit. Rejected: H1a and H1b need the two parts separately.
  - Let any cue, including report detail, inform the non-developer rating. Rejected: it would make the non-developer comparisons circular.
- **Reason:** These are the minimum changes that the hypotheses in D-002 and the coding in D-003 need.

---

## D-005: Gold set design and the pilot's go/no-go rule

- **Date:** 2026-12-09
- **Decision, gold set:**
  - **Size.** At least 300 conversations are hand-labelled, including every problem moment in them. The final number is set after the pilot measures the local model's accuracy.
    - **Our calculation's assumptions:** a 40% fix rate after less-detailed reports, 80% power, two-sided α = .025, a design effect of 1.2, and model accuracy of 85-95% on report type and 80-90% on fix outcome.
    - **Moments needed:** detecting a 10-point gap in H1b needs about 560-990 hand-labelled problem moments when the pool holds 3,000 or more moments and the two report types are equally common. It needs about 800-1,390 if less-detailed reports are three times as common.
    - **Harder cases:** smaller pools need more. H1a, which uses only moments with a visible error, needs more again.
    - **Expected yield:** 300 conversations are expected to hold about 400 problem moments (an estimate).
  - **Sampling.** Conversations are sampled at random within strata of project complexity × has a problem moment, both taken from the model's tags. Any further strata need a later entry, made before the gold sample is drawn.
    - Each conversation's selection probability is recorded, because the PPI++ correction needs it.
    - Conversations with problem moments are oversampled.
  - **Pilot labels.** The 50-100 conversations labelled during the pilot are used to tune the tagging prompt and are kept out of the gold set.
- **Decision, pilot go/no-go:** the pilot decides on feasibility only, from counts, never from outcomes. No fix rate by report type is computed from the pilot's tags or labels.
  - **GO** if the pilot projects at least 2,000 problem moments with a following user message in the data the study will use.
  - **If the projection falls short,** the reserved later WildChat data (D-006) may be added. That change gets its own entry here before any fix rate is computed, including how the later data's templated traffic is filtered.
  - **Few non-developers.** If fewer than 100 likely non-developer build conversations are projected, the non-developer parts become descriptive only: rates with confidence intervals, without significance tests. It is still GO.
  - **NO-GO** only if the problem-moment count fails. The project then switches to a fallback research question.
- **Still open:**
  - how the pilot's projections are computed, and whether adding the reserved data is automatic when the projection falls short;
  - the rule that turns the pilot's measured accuracy into the final gold-set size.
- **Options considered:**
  1. GO only if a difference in fix rates is visible in the pilot's ~200 conversations. Rejected: at that size a real 10-point gap is easily invisible, and looking at outcomes would break the rule that hypotheses come before data.
  2. Feasibility only. **Chosen.**
- **Reason:** Our calculation uses the same assumptions as the gold-set sizes above.
  - Even if every moment is hand-labelled, a 10-point gap needs at least about 1,120 problem moments with a known outcome (fixed or not fixed). It needs about 1,510 if less-detailed reports are three times as common.
  - At 2,000 or more moments, the gold set, not the pool, mostly limits H1b.
  - H1a uses only moments with a visible error, about half of them. At 2,000 moments it cannot detect a 10-point gap even with every moment hand-labelled.

---

## D-006: Data scope for version 1

- **Date:** 2026-12-09
- **Decision:**
  - **Main dataset.** WildChat-4.8M conversations with a timestamp before 2024-09-01 00:00:00, as stored in the dataset; the timestamps carry no time zone. There are 1,033,122 of them, in the first 28 of the dataset's 86 files (3.94 GB). English only.
  - **Later WildChat data in reserve.** The conversations from September 2024 to July 2025 (2,166,738 of them) are held in reserve.
    - 8,702 of them, from 1-5 September 2024, are in the 28th file and are dropped by the date filter.
    - The rest are in 58 further files (11.34 GB) that are not downloaded.
    - The reserve is a backup if the pilot projects too few problem moments (D-005).
    - It also allows an optional check on newer AI models after the main results, if time allows.
  - **Moderation.**
    - Conversations are filtered with the dataset's own moderation flags. This release already removed every flagged conversation upstream, so the filter removes nothing more.
    - Stricter moderation-score thresholds are used only to screen excerpts before display.
  - **Public outputs.** Raw dataset files and full conversations are never committed or published. Public outputs show aggregate results and short excerpts only.
    - Excerpts are at most 25 words and anonymised, with no names, emails, URLs, keys or personal details.
    - They come only from datasets whose licence allows sharing excerpts.
  - **Identifying fields.** Hashed IPs and other identifying fields are not stored. The analysis clusters by conversation only. Conversations from the same user cannot be linked, so intervals may be somewhat too narrow.
  - **Reddit is not used.** Its posts contain no AI reply and no follow-up message, so they cannot show whether a problem got fixed. TechCrunch (30 September 2026) also reports that Reddit is ending public API access in March 2027.
  - **No embeddings.** Grouping similar problem reports with embeddings is left out of version 1, because no hypothesis uses it.
  - **Decided later.** The robustness check across AI models and the developer comparison dataset will be fixed in a later entry. That entry comes before any data for them is downloaded and before any result is split by AI model or compared with developers.
- **Still open:** whether templated or duplicate conversations are removed from the main data. The date cut reduces templated, API-like traffic but does not remove it.
- **Options considered (date range):**
  1. All dates in the main tests, with a filter for templated traffic. Rejected: Hicke & Tomlinson (EMNLP 2026) found huge spikes of API-like, templated traffic in the later data, and analysed only conversations from before September 2024. Even after templates were removed, unusual traffic remained.
  2. Before September 2024 only, with the later data dropped. Rejected: it gives up both the backup and the only newer-model data.
  3. Before September 2024 for the main tests, with the later data in reserve. **Chosen.**
- **Reason:** The main tests need conversations between people and an AI, and the later data has huge spikes of templated, API-like traffic. Using it would cost an 11 GB download, an unproven filter, and extra tagging and labelling, so it is used only if needed.
