# BugHound Mini Model Card (Reflection)

Fill this out after you run BugHound in **both** modes (Heuristic and Gemini).

---

## 1) What is this system?

**Name:** BugHound

**Purpose:** Analyze a Python snippet, propose a fix, and run reliability checks before suggesting whether the fix should be auto-applied.

**Intended users:** Students learning agentic workflows and AI reliability concepts.

---

## 2) How does it work?

BugHound follows an agentic workflow with five steps:

- **PLAN:** Plans the code scanning and fix proposal workflow.
- **ANALYZE:** Examines the Python code for potential issues using heuristics or Gemini. If Gemini returns invalid JSON, it falls back to heuristics.
- **ACT:** Proposes a code fix using Gemini or the heuristic fixer. If Gemini returns an empty response or encounters an error, it falls back to heuristics.
- **TEST:** Evaluates the proposed changes using the risk assessor.
- **REFLECT:** Reviews the risk score and determines whether the fix is safe enough to auto-apply or requires human review.

Heuristics use predefined rules to detect and fix common issues. Gemini uses an AI model to analyze and rewrite code when enabled. If Gemini cannot provide a valid response, BugHound uses its heuristic fallback.

---

## 3) Inputs and outputs

**Inputs:**

- I tested a clean Python function that adds two numbers using logging.
- I tested a function containing a print statement, a bare `except:` block, and a TODO comment.
- I tested a comments-only Python snippet with no executable statements.
- I also tested a function that calculates a ratio using division and exception handling.

**Outputs:**

- Code Quality issues, such as print statements.
- Reliability issues, such as bare `except:` blocks.
- Maintainability issues, such as TODO comments.
- Proposed fixes, including replacing print statements with logging and modifying bare exception handling.
- Risk reports containing a risk level, numerical score, reasons, and an auto-fix recommendation.

**Observed risk results:**

- Clean code: LOW risk, score 100, auto-fix YES.
- Mixed issues: HIGH risk, score 0, auto-fix NO.
- Comments-only input: LOW risk, score 100, auto-fix YES.

---

## 4) Reliability and safety rules

**Rule 1: Severity-based penalties**

- **What does the rule check?** It subtracts points based on issue severity: High (-40), Medium (-20), and Low (-5).
- **Why might that check matter for safety or correctness?** More serious issues should reduce confidence in a proposed fix.
- **What is a false positive this rule could cause?** A high-severity issue might be detected even when the code handles the situation safely.
- **What is a false negative this rule could miss?** An important issue that the analyzer fails to detect could leave the risk score too high.

**Rule 2: Code-length reduction**

- **What does the rule check?** It subtracts 20 points if the fixed code is less than half the length of the original code.
- **Why might that check matter for safety or correctness?** A large reduction could indicate that important code was accidentally removed.
- **What is a false positive this rule could cause?** A legitimate refactoring that makes code shorter could be penalized.
- **What is a false negative this rule could miss?** A dangerous change that removes only a small amount of code might not trigger the rule.

**Rule 3: Missing return statements**

- **What does the rule check?** It checks whether return statements appear to have been removed.
- **Why might that check matter for safety or correctness?** Removing a return statement could change a function's behavior.
- **What is a false positive this rule could cause?** A return statement might be intentionally removed because the function no longer needs to return a value.
- **What is a false negative this rule could miss?** A behavior-changing modification that does not remove a return statement might go undetected.

**Rule 4: Over-editing detection**

- **What does the rule check?** It uses Python's `SequenceMatcher` to compare the original code with the proposed fix. If their similarity is below 50%, it subtracts 40 points from the risk score.
- **Why might that check matter for safety or correctness?** A rewrite that changes too much of the original code could introduce unexpected behavior or remove important functionality.
- **What is a false positive this rule could cause?** A legitimate major refactoring could be flagged as risky even if the new code is correct.
- **What is a false negative this rule could miss?** A dangerous change that keeps more than 50% similarity could pass this check.

---

## 5) Observed failure modes

**1. A time BugHound missed an issue it should have caught:**

During Gemini mode testing, the analyzer sometimes returned output that could not be parsed as valid JSON. BugHound rejected the response and fell back to heuristics. This made it difficult to determine whether Gemini independently identified all the issues.

**2. A time BugHound suggested a fix that felt risky, wrong, or unnecessary:**

During testing with a print statement and bare `except:` block, the Gemini fixer returned an empty response. BugHound had to fall back to its heuristic fixer. Also, the risk assessor gave the mixed-issues example a score of 0 because of multiple penalties, making it very conservative.

**3. Over-editing guardrail test:**

I added a regression test that compares an original calculation function with a completely different proposed rewrite. The risk assessor identifies the excessive changes, lowers the risk score, and prevents automatic fixing. The test passes with the new guardrail.

---

## 6) Heuristic vs Gemini comparison

- **What did Gemini detect that heuristics did not?** I could not reliably identify any additional issues detected independently by Gemini because its analyzer responses sometimes failed JSON validation and triggered heuristic fallback.
- **What did heuristics catch consistently?** Heuristics consistently detected print statements, bare `except:` blocks, and TODO comments in my tested examples.
- **How did the proposed fixes differ?** The heuristic fixer made predictable changes, such as replacing print statements with logging. Gemini was intended to rewrite code, but some responses were empty or unusable, causing heuristic fallback.
- **Did the risk scorer agree with your intuition?** Yes. Clean code received a low-risk score, while code containing multiple issues received a high-risk rating and was not approved for automatic fixing. However, the score of 0 may be overly conservative.

---

## 7) Human-in-the-loop decision

**Describe one scenario where BugHound should refuse to auto-fix and require human review.**

If a proposed fix changes important program behavior, removes return statements, or modifies exception handling in a potentially unsafe way, BugHound should require human review.

- **What trigger would you add?** A high-risk score or detection of potentially behavior-changing modifications.
- **Where would you implement it (risk_assessor vs agent workflow vs UI)?** In the risk assessor, with the agent workflow using the result to prevent automatic fixing.
- **What message should the tool show the user?** "Human review required: The proposed changes may affect program behavior. Please inspect the modified code before applying this fix."

---

## 8) Improvement idea

**Propose one improvement that would make BugHound more reliable without making it dramatically more complex.**

One improvement would be to add Python syntax validation before accepting a proposed fix. BugHound could use Python's built-in `compile()` function to check whether the proposed code is syntactically valid. If validation fails, the system should reject the proposed fix and preserve the original code or use a safe fallback. This would help prevent invalid Python code from being accepted.
