Idea
  ↓
User Stories
  ↓
Gherkin Scenarios
  ↓
Schema Updates
  ↓
Functional Tests
  ↓
Code Generation

0. Set up your working structure

In your repo:

prompts/

generate_user_stories.md

generate_gherkin.md

generate_schema.md

generate_functional_tests.md

generate_code.md

docs/idea.md (your initial idea, free-form text)

schema/ (JSON/YAML schemas)

tests/ (functional tests)

src/ (application code)

You’ll use the prompt files as templates you copy into ChatGPT / CODEX with the placeholders filled in.

1. Idea → User Stories (ChatGPT)

Goal: turn a fuzzy idea into a small, testable set of user stories.

Write your idea in docs/idea.md in your own words.

Open prompts/generate_user_stories.md.

Replace placeholders:

{{idea_text}} → paste content from docs/idea.md

{{context_text}} → any constraints (stack, domain assumptions, etc.).

Paste that filled-out template into ChatGPT (this model), not CODEX.

ChatGPT returns a set of user stories.

You:

sanity-check them (scope, naming, missing flows),

maybe tweak wording,

save as docs/user_stories.md and commit.

At this point you’ve frozen intent at a user level.

2. User Stories → Gherkin (ChatGPT)

Goal: convert intent into precise, Given–When–Then behavior.

Open prompts/generate_gherkin.md.

Fill placeholders:

{{user_stories_text}} → paste docs/user_stories.md

{{context_text}} → any existing Gherkin if you have it.

Paste the filled template into ChatGPT.

ChatGPT returns one or more Gherkin Feature blocks with Scenarios.

You:

check each scenario for correctness and coverage,

remove/merge anything that’s redundant,

maybe add a couple of manual edge cases,

save as specs/features/<something>.feature and commit.

Now you have behavioral spec in a form you can trace.

3. Idea + Stories + Gherkin (+ existing schema) → New Schema (ChatGPT)

Goal: derive or extend the data model so it can support those behaviors.

Open prompts/generate_schema.md.

Fill placeholders:

{{idea_text}} → from docs/idea.md

{{user_stories_text}} → from docs/user_stories.md

{{gherkin_text}} → from specs/features/*.feature

{{existing_schema_text}} → current schema, if any.

Paste into ChatGPT.

ChatGPT responds with:

an entity list,

field definitions,

relationships,

plus a machine-readable JSON/YAML version.

You:

enforce consistency with your naming conventions,

prune or adjust any over-design,

check that every Gherkin scenario can be backed by this schema,

save as schema/domain_schema.json (and/or ORM models) and commit.

Now you have a single source of truth for domain data.

4. New Gherkin + New Schema → Functional Tests (ChatGPT → CODEX)

Goal: turn your behavioral spec + schema into executable tests.

Open prompts/generate_functional_tests.md.

Fill placeholders:

{{gherkin_text}} → specs/features/*.feature

{{schema_text}} → schema/domain_schema.json

{{app_type}} → e.g. “REST API”

{{language_and_framework}} → e.g. “Python + FastAPI + pytest + httpx”.

Paste into ChatGPT.

ChatGPT returns:

a strategy summary,

a Scenario–>test mapping,

one or more test files (e.g. tests/test_uploads_functional.py),

optional fixtures/helpers.

At this point you have test code, but it might need stitching into your existing project.

Copy those test files into your repo.

Run them locally: pytest tests/test_uploads_functional.py

Everything should fail (no implementation yet) but import paths and basic structure should be correct.

If there are import/path issues, this is where you:

open CODEX,

paste the failing test file, error output, and a short brief,

ask CODEX to adjust paths/fixtures so the test suite at least runs.

You now have a clean, runnable set of failing functional tests that encode behavior and schema.

5. Functional Tests + Schema → Code (ChatGPT for plan, CODEX for implementation)

Goal: generate code that makes the tests go green.

You can split this into two roles:

5a. Use ChatGPT as architect

Open prompts/generate_code.md.

Fill placeholders:

{{idea_text}}, {{schema_text}}, {{tests_text}} (paste the main functional test file),

{{app_type}}, {{language_fw}}, {{persistence_layer}}, {{project_layout}}.

Paste into ChatGPT.

ChatGPT returns:

a design overview,

a set of file-level code blocks (main.py, routers/*.py, services/*.py, models.py),

a checklist showing how each test should be satisfied.

You can either:

directly copy this code into your repo, or

treat it as a design and let CODEX do the actual editing/integration.

5b. Use CODEX as your coding agent

Typical loop:

In CODEX, give it:

the high-level design from ChatGPT (or the same generate_code.md prompt),

the test files,

current repo tree (pasted or described).

Ask CODEX to:

create/modify the files under src/ per the design,

run pytest (if supported) or at least reason about making tests pass.

Locally, you:

run pytest,

capture failures,

feed failing traces back into CODEX with a short instruction:

“Here are the failing tests and traceback. Fix the implementation, keep public API and tests unchanged.”

Iterate until all tests pass.

So you’re essentially doing test-driven development, with:

ChatGPT producing specs, schema, and tests.

CODEX implementing and refactoring the code to satisfy those tests.

You acting as the control loop: reviewing outputs, curbing hallucinations, and deciding when to lock in a version.

6. Human-in-the-loop checkpoints

The key control points where you intervene:

After User Stories: check the problem definition hasn’t drifted.

After Gherkin: check behavior is complete, realistic, and not overspecified.

After Schema: check it matches how you actually want to store/query data.

After Tests: check the tests encode what you really care about (and aren’t overly brittle).

After Code: review structure, performance implications, and integration with the rest of your system.

You keep all of these as versioned artifacts in Git, so if a later iteration goes off the rails, you roll back to the last good spec/test/code combination and re-run the pipeline.

That’s the workflow: ChatGPT for thinking and structure, CODEX for concrete code changes, you for governance and taste/
