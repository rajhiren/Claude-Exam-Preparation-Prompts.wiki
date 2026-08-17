<html><head></head><body><h1>Claude Certification Exam Simulators (Prompt Pack)</h1>
<p>Three copy-paste prompts that turn any capable AI chat tool into a full Pearson VUE style mock exam engine for Anthropic's Claude Certification Program:</p>

Prompt file | Certification | Code | Items | Time | Pass mark
-- | -- | -- | -- | -- | --
CCAO-F-Associate-Exam-Simulator-Prompt.md | Claude Certified Associate - Foundations | CCAO-F | 60 | 120 min | 720 / 1,000 (scaled)
CCDV-F-Developer-Exam-Simulator-Prompt.md | Claude Certified Developer - Foundations | CCDV-F | 53 | 120 min | 720 / 1,000 (scaled)
CCAR-F-Architect-Exam-Simulator-Prompt.md | Claude Certified Architect - Foundations | CCAR-F | 60 (4 scenarios drawn from a bank of 6) | 120 min | 720 / 1,000 (scaled)


<p>Every prompt is locked to the official public exam guide for its credential: exact item counts, domain weightings, item formats (single-answer and multiple-response), timing, scenario structure, and scoring model.</p>
<h2>Features</h2>
<ul>
<li><strong>Interactive exam app.</strong> By default the AI builds a clickable, single-file exam application in its rendered app view: radio buttons for single-answer items, checkboxes for multiple-response, Back / Next / Flag buttons, a question navigator grid, a pre-submit review screen, and a live countdown timer with auto-submit at zero. A command-driven chat mode is the fallback for tools without a rendered view.</li>
<li><strong>Four difficulty levels.</strong> Moderate (warm-up), Hard (real exam level), Very Hard (above real exam, the default), and Exam Realistic (mirrors the official sample item style, for score prediction).</li>
<li><strong>Blueprint-true question allocation.</strong> Items are generated per domain to match the official weightings, including the Architect exam's random 4-of-6 scenario draw.</li>
<li><strong>Distractor engineering.</strong> Each prompt carries a trap library of real-world misconceptions so wrong options are genuinely tempting, not filler.</li>
<li><strong>Proper exam conditions.</strong> No feedback until you submit, no encouragement, flag and review supported, multiple-response scored all-or-nothing.</li>
<li><strong>Score report and remediation.</strong> Estimated scaled score, pass or fail call, domain breakdown table, weakest objectives, and a 5-day study plan pointing at official documentation.</li>
<li><strong>Review and drill modes.</strong> Post-exam walkthrough of every miss with per-distractor rationale, plus 10-question targeted drills on weak domains.</li>
</ul>
<h2>Quick start</h2>
<ol>
<li>Pick the prompt file for your exam.</li>
<li>Paste the entire file into a fresh chat with a capable AI model (see model notes below).</li>
<li>Choose your mode (FULL / HALF / SPRINT / DRILL), difficulty level, and interface (APP or CHAT).</li>
<li>Start a real timer on your phone or watch as instructed, then begin.</li>
<li>After submitting, run REVIEW, then DRILL your two weakest domains.</li>
</ol>
<p>Treat 80 percent or better at Hard or Very Hard, or 85 percent at Exam Realistic, as a green light to book the real exam.</p>
<h2>Works on any LLM</h2>
<p>The prompts are written to be model-agnostic. They avoid vendor-specific commands and describe the interactive app generically, so they run on Claude, ChatGPT, Gemini, Copilot, local models, or anything else that can follow structured instructions.</p>
<p>Practical notes:</p>
<ul>
<li><strong>Use the strongest model available.</strong> Question quality, distractor plausibility and blueprint discipline all degrade on small models. Frontier-class models produce the best exams.</li>
<li><strong>Interactive app support varies.</strong> Claude Artifacts, ChatGPT Canvas and Gemini Canvas all work. If your tool cannot render an app, choose CHAT mode; everything still works, minus the clickable buttons and live timer.</li>
<li><strong>Do not open the app's code view during an exam.</strong> Answer keys are embedded in the generated code. That is unavoidable for a client-side app and fine for practice, as long as you do not peek.</li>
<li><strong>Long context helps.</strong> A full 60-item session plus review is a long conversation. Models with large context windows hold blueprint discipline better late in the session.</li>
</ul>
<h2>Integrity and disclaimers</h2>
<ul>
<li><strong>Not affiliated.</strong> This project is not affiliated with, endorsed by, or sponsored by Anthropic or Pearson VUE. Claude, Anthropic and Pearson VUE are trademarks of their respective owners.</li>
<li><strong>No real exam content.</strong> These prompts instruct the AI to generate original practice items from the publicly published exam blueprints only. Real exam items are confidential and NDA-protected. Do not contribute real exam content to this repository; such contributions will be rejected.</li>
<li><strong>Blueprints change.</strong> Exam details here reflect the Version 1.0 exam guides (effective July 2026). Always download the current official exam guide from the Anthropic Partner Academy before booking, and update these prompts if the blueprint moves.</li>
<li><strong>Scores are estimates.</strong> The simulators use a transparent linear approximation of scaled scoring. The real exams use equated scaled scoring, so treat simulated scores as directional, not predictive to the point.</li>
<li><strong>AI-generated questions can be imperfect.</strong> The prompts include accuracy guardrails and a quality gate, but LLMs can still produce a flawed item. If an answer feels wrong, check the official documentation at docs.claude.com; the docs win every time.</li>
</ul>
<h2>Privacy</h2>
<p>These are plain-text prompt files. They collect nothing, phone home to nothing, and contain no personal data. Your exam sessions live entirely inside whatever AI tool you paste them into, subject to that tool's own privacy policy.</p>
<h2>Repository structure</h2>
<pre><code>.
|- README.md
|- EXPLAINER.md                                  (why this exists and how it was designed)
|- LICENSE                                       (MIT)
|- CCAO-F-Associate-Exam-Simulator-Prompt.md
|- CCDV-F-Developer-Exam-Simulator-Prompt.md
|- CCAR-F-Architect-Exam-Simulator-Prompt.md
</code></pre>
<h2>Contributing</h2>
<p>Issues and pull requests are welcome, particularly:</p>
<ul>
<li>Blueprint updates when Anthropic publishes revised exam guides</li>
<li>Better distractor patterns for the trap libraries</li>
<li>Fixes where a generated item style drifts from the official sample style</li>
<li>Translations of the prompt scaffolding (question content should stay in English, matching the real exams)</li>
</ul>
<p>Please do not submit: real exam questions, content that violates the certification NDA, or vendor-specific instructions that break portability.</p>
<h2>Licence</h2>
<p>MIT. See <code>LICENSE</code>.</p></body></html>