---
name: read-workspace
description: Read an Aurenix workspace when the user asks about their brands, AI visibility, missed answers, cited sources, fact checks, audit issues, or the work plan. Use it after the Aurenix plugin is connected.
---

Use this skill when the user asks about their own Aurenix workspace. The user's instructions come first. These steps apply when the user has not asked for a different source or format.

The tools are read-only. A connection does not make an assistant mention the brand. Checks run automatically every 2 weeks, plus checks the workspace runs on demand. Do not describe the data as a daily run.

1. Call `list_brands`. If the workspace has no brands, say so and stop.
2. If the user did not name a brand and more than one brand is returned, ask which brand to use. If they said "my first brand" or there is only one, use that brand id.
3. For a phone number, address, hours, or price, call `get_facts` and use only those fields. If a field is empty, say it is not in Facts. Do not fill it from memory, the website, or another tool.
4. For visibility, call `get_visibility`. For answers that left the brand out, call `get_gap_analysis`. For cited sources, call `get_sources`. For stored fact checks, call `get_fact_checks`.
5. For the audit or what to fix, call `get_audit_summary`, `list_audit_issues`, and `get_work_plan`. Call `get_issue` or `get_fix` only when the user asks about one issue.
6. Report the tool results. Name the brand and the dates the tools returned. If a tool returns no rows, say there is no stored result for that request.
7. Do not change Facts, mark an issue resolved, or promise that an assistant will name the brand.
