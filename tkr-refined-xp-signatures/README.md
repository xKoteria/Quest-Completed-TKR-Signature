# Koteria dynamic signatures
Two transparent 910 × 40 pixel PNGs in Plancke-reference pixel-textured XP bar style.
TKR fill = gold trophies divided by the next ranked player's gold count plus one (not a guarantee of rank advancement in a tie). Quests fill = progress toward the next 1,000 quests. Green quest preview displays ? until actual data is available.

## Setup
1. Create a public GitHub repository named tkr-signature and upload all files, including the hidden .github directory.
2. In Settings → Secrets and variables → Actions, create a repository secret named HYPIXEL_API_KEY containing an authorized Hypixel API key obtained via https://developer.hypixel.net/. Never commit or share the key. Use a key permitted for this automated application.
3. In Settings → Pages, select GitHub Actions as the source.
4. Open Actions → Update TKR signature → Run workflow.
5. After successful deployment, insert these into your forum signature (replace USER):

[IMG]https://USER.github.io/tkr-signature/tkr.png[/IMG]
[IMG]https://USER.github.io/tkr-signature/quests.png[/IMG]

Daily scheduled updates; forum image caching may delay changes. If either data request fails, deployment stops and the last deployed images remain unchanged. Live automated requests and deployment are not tested. If the leaderboard denies access, use an authorized source instead. GitHub may disable schedules after prolonged inactivity.

Local preview: pip install -r requirements.txt; python generate.py --sample. Live: set HYPIXEL_API_KEY in environment and run python generate.py. The included texture assets are required. Quest count uses completionCount when available, falling back to the length of completions for older records.
