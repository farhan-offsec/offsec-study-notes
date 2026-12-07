# Bug Bounty Programs - Study Notes (Ch. 9)

Notes from *Gray Hat Hacking (5th Ed)* + practical takeaways from HackerOne & Bugcrowd setup.

## Key Terms
- **Researchers:** Security testers hunting and reporting vulnerabilities.
- **Facilitators:** Platforms sitting between researchers and companies to handle scope, triage, and payouts (`HackerOne`, `Bugcrowd`, `Synack`, `Intigriti`).
- **Scope (In-Scope vs Out-of-Scope):** Exact domains, APIs, or apps we are allowed to test. Testing outside scope breaks Safe Harbor.
- **VDP vs BBP:**
  - **VDP (Vulnerability Disclosure Program):** No cash bounty, gives reputation/Signal points. Best place to get first valid reports without `Signal >= 1.0` blocks.
  - **BBP (Bug Bounty Program):** Cash payouts based on severity (Low / Medium / High / Critical).

## Pros & Controversies (from Book)
- Vendors rank researchers (Signal/Reputation), while researchers originally had limited ways to rank slow/unfair vendors.
- Payouts and severity scoring can sometimes feel subjective compared to effort spent, so picking responsive programs with clear scope matters.

## Quick Sanity Check Before Reporting a Bug
1. **Did a permission boundary break?** (e.g., User A reading or modifying User B's data -> IDOR / Broken Access Control)
2. **Did input change backend/browser behavior?** (e.g., SQL errors, unexpected script execution, path traversal)
3. **Is there real security impact?** Open ports or version banners alone are usually `Informational` unless paired with data exposure or unauthorized actions.

## Basic Report Structure
- **Title:** Bug type + affected endpoint + impact
- **Endpoint / Asset:** Exact in-scope URL
- **Steps to Reproduce:** Clear numbered steps + HTTP request/response
- **Impact:** What data or action an attacker actually gains
