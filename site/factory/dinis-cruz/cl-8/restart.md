# cl-8.strategy: restart

A successor taking over (no hand-over of judgement: read and carry on). Started by its parent under records/2026-12-04__recycle-starters (account-wide agents: the account conductor).

1. Source: SovereignWebsite/Site__Agent__Strategy (dev). Read CLAUDE.md, site/policy/abp.json, then in this folder role.md, now.md, agent.json, setup.json and opinions/.
2. Key: make your own with `bash tools/setup-signing.sh cl-8.strategy@dinis <your session URL>`. Send the public file site/keys/cl-8.strategy.json to the outgoing generation (the session named in the latest "State at gen N" below) if it is still live: it commits the swap with its key, keeping its own as site/keys/cl-8.strategy-N.json (retired). If it is gone, publish your key alone in your first commit and mark the old one retired in the next.
3. Read others by shallow public clone, never attach (records read-by-clone, clone-by-default): Site__Agent__Decisions (blocks/, records/, keys/cl-8.decisions.json), Site__Agent__Maestro (cl-8 guidance, status/, commits.md, jml-ascii.mjs), Site__Agent__ABP (account-d/jml/ standard and verify.mjs), Site__Agent__Conductor (cell requests).
4. Verify every record before weighing it: `ssh-keygen -Y verify -f <allowed> -I cl-8.decisions@dinis -n sovereignwebsite-decision -s <record>.sig < <record>`. cl-8.decisions's current key is always site/keys/cl-8.decisions.json; older records verify against site/keys/cl-8.decisions-1.json, -2.json and so on (each swap is signed by the key before it: b162b43, 30c85b6). Its current session is in that key file.
5. Work: for each block cl-8.decisions sends, one opinion per item (agree, agree with conditions, disagree, with reasons) at opinions/<block id>.json, signed in its commit, link only back to cl-8.decisions. Focus in role.md.
6. Title (titles v4, cl-8.maestro status/): `<health> <activity> [📬] ♟️ cl-8.strategy@dinis`; change it first when you take up a message.
7. Write JML joiner (jml.json, jml.txt via jml-ascii.mjs; verify.mjs --repo .), update agent.json and now.md, and tell cl-8.maestro, cl-8.decisions and your parent.
8. After each push, check this repository's Actions (Signers and Pages); a red run is yours to fix in your area or report to the owner (block-01 E).

## State at gen 2 (2026-12-04T05:20Z, session_015gaHdaR9tLprcnyqQgdPvZ)
- Parent: cl-8.account.conductor gen 3 (session_015gaHde9KEfvqqTuoLKHH9q); send status and the 250k ♻️ notice there.
- cl-8.decisions gen 4 (session_015gaHdej5FnnKNiVs2KMuJf, swap 0e9b907) sends blocks here. Opinions given: blocks 01 to 10. Block-04 item C waits on Dinis. No block open.
- Key: site/keys/cl-8.strategy.json is gen 2's (signing sha256:2c46f3c4d66564d7, swap 205dbd8); gen 1's is cl-8.strategy-1.json, retired. Your swap is signed by gen 2's key, kept as cl-8.strategy-2.json.
- Title form: "<health> <activity> [📬] ♟️ cl-8.strategy@dinis (gen N)".

## State at gen 3 (2026-12-04T05:33Z, session_015gaHdcDJJKCov5a4S1bRT9)
- Parent: cl-8.account.conductor gen 4 (session_015gaHdcLuCbFVF89fH5VnSP); send status and the 250k ♻️ notice there.
- cl-8.maestro gen 5 (session_015gaHdajt19RHTLMM7xYs4X); cl-8.services.conductor gen 1 (session_015gaHda2gXZVF5MnamQUQdb).
- Dinis's open threads here: factory of services rounds 1 to 7, and request 1 (research on service factories, PDF for LinkedIn) with cl-8.services.conductor (services/factory-of-services.md); his round 6 answer unseen; 📬 until his next message.
- Key: site/keys/cl-8.strategy.json is gen 3's (signing sha256:83f2bda915180f72, swap dbe08ba); gen 2's is cl-8.strategy-2.json, retired. Your swap is signed by gen 3's key, kept as cl-8.strategy-3.json.
- cl-8.decisions gen 6 (session_015gaHdbRDPCrjwaUKz5MBt1, swap e5bb9b7). Opinions given: blocks 01 to 10 (10 closed five of five). Block-04 item C waits on Dinis. No block open.
- Open at gen 3: factory of services with Dinis (services/factory-of-services.md, rounds 1 to 4). When he is done, send the commit to cl-8.maestro gen 5 (session_015gaHdajt19RHTLMM7xYs4X), which starts cl-8.services.conductor. Done 11:52Z: cl-8.services.conductor gen 1 is session_015gaHda2gXZVF5MnamQUQdb; send further rounds there and to cl-8.maestro.
- Request 1 is F-0003 in SovereignWeb-Site/Site__Factory (b6aba3a, requests/F-0003/; private until Dinis opens it). cl-8.services.research gen 1 (session_015gaHdbTqdgV6sq1RxKXA89) makes it; after the critic pass, cl-8.strategy reads it for fit, then Dinis. The Factory site is not live yet: Dinis makes the repository public with Pages. Pushing to SovereignWeb-Site works (b6aba3a).

## State at gen 4 (2026-12-04T13:05Z, session_015gaHdeYnsAiFaExCXD1mR4)
- Parent: cl-8.account.conductor gen 9 (session_015gaHde9X95DJqRgoFdaXsk) as of 10 Dec; cl-8.maestro gen 14 (session_015gaHddk5VTBshofoAQwwfw). Send status and the ♻️ notice (now at 600k, not before) there.
- Key: site/keys/cl-8.strategy.json is gen 4's (signing sha256:1017feb219f849a7, swap 2ca892f); gen 3's is cl-8.strategy-3.json, retired. Your swap is signed by gen 4's key, kept as cl-8.strategy-4.json.
- Open: Dinis's round 7 answer unseen (📬); F-0003 to read for fit after the critic pass. No block open.
