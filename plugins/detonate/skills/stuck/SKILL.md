---
name: stuck
description: Finds which step a DETONATE REAL buyer is stuck at and whose move it is, his or ours. Changes nothing.
---

# DETONATE find where a buyer is stuck (REAL)

1. Load the `detonate:rules` skill and follow it for the rest of the session. Run `whoami` (`mcp__plugin_detonate_detonate-real__whoami`): it must say REAL. If not, stop and say so.
2. Call `get_procedure` with `name: "stuck"`.
3. If its `contract_version` is not `1`, stop and say exactly: "This plugin is out of date. Run /plugin marketplace update detonate-claude, then /reload-plugins." Do nothing else.
4. Follow the steps it returned, in order. It only reads: change nothing and message no one.
