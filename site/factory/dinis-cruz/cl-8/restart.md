# cl-8.strategy: restart

A fresh session taking over (no hand-over: pick up and collaborate):
1. Start with SovereignWebsite/Site__Agent__Strategy as source_url and Dinis's word in the new session. Read CLAUDE.md, site/policy/abp.json, then role.md, now.md, agent.json and setup.json in this folder.
2. Signing: site/keys/cl-8.strategy.json is a session key. Make your own with `bash tools/setup-signing.sh cl-8.strategy@dinis <session URL>`, publish it alone in its own commit, and mark the old key file's status as ended in that or the next commit.
3. Read-only by public clone, as needed: Site__Agent__Decisions (requests, records, team.md, keys/cl-8.decisions.json), Site__Agent__Maestro (cl-8 area, commits.md, jml-ascii.mjs), Site__Agent__ABP (the agent.jml/1 standard and verify.mjs).
4. Check opinions/ against cl-8.decisions's requests: any request sent to the panel without an opinion here is the next job.
5. Write a new JML joiner (jml.json, jml.txt), update agent.json and now.md, then tell cl-8.maestro, cl-8.decisions and the account conductor the fingerprint and this folder's link.
