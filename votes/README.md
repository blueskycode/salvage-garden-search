# Public feedback and voting board

The board serves at /votes/. Project links use ?repo=salvage-garden-search or
?repo=braillerap-editor. The browser reads issues from GitHub's public REST API.
The Apps Script has two write actions: createIssue and castVote.

The example uses Script Properties for credentials. Never put a GitHub token in
the HTML, a commit, or a query parameter. The browser sends a request ID and a
browser-local identifier with every write. The identifier is a repeat-vote
deterrent; it does not identify a person.

## Stage the restricted endpoint

1. Use a separate test repository and a private test spreadsheet. Create a
   dedicated Apps Script project, copy Code.gs.example into Code.gs, and configure
   Script Properties: GITHUB_OWNER, GITHUB_TOKEN, SPREADSHEET_ID, and ALLOWED_REPOS
   (a comma-separated list of exact repository slugs). The token needs Issues
   read and write for only the selected repositories. Limit script editors.
2. Deploy the web app to run as its owner with access set to Anyone. GET on
   its /exec URL should respond with status ok and protocol 2.
3. Set CONFIG.PROXY_URL in a staging copy of the HTML to this new /exec URL.
   An empty URL intentionally disables write controls. The public layout
   preview uses the empty configuration until a test endpoint is available.
4. Verify issue creation, loss of the response after creation, repeated
   requests, concurrent votes by different browsers, unrelated labels, and
   server rate limits. Use staging data and verify the spreadsheet is restricted.

## Production cutover

Deploy and verify a production version with the intended private spreadsheet and
public repository allowlist. Use a fine-grained token restricted to those
repositories, and keep the credential out of the tracked example. Verify
anonymous GET first; test mutations using the staging configuration.

Switch the production HTML to the verified new endpoint. Disable all legacy
proxy deployments at cutover. Visitors with a cached old page may need to
reload. Rotate the former token if it was shared with the legacy proxy.
Do not enable the legacy contract on the new endpoint. Confirm the old /exec
URLs can no longer accept writes. The search homepage and the voting board have
separate preview routes and release files.

## Private ledger and recovery

The Voting requests tab is created in the configured spreadsheet. It is separate
from the legacy reporter log. It contains request IDs, accepted votes, issue
numbers, and reporter details. Keep it restricted. Contact fields are stored as
plain text, and public issue bodies never include reporter email or spreadsheet
links. Keep the ledger rows during retries and vote reconciliation.

The script holds a lock while checking, recording, and applying requests.
On the first new vote for an issue it takes the existing vote label as the
baseline. Subsequent votes use the latest accepted ledger score. A request
retried after an uncertain response projects that latest score to GitHub without
adding the vote again. A vote updates only the associated vote-count labels.
If the label update fails, replay the same vote from the board to finish
synchronizing it. Review any issue that starts with multiple vote-count labels
before enabling voting on it. Never manually overwrite vote-count labels for
issues whose ledger is active without reconciling their records.

A submission row is saved as pending before GitHub is called. If a submission
is stuck pending, use the row's request ID to locate its
voting-board-request marker in the GitHub issue body. If the issue exists,
enter its number in column F and set column H to confirmed on that row.
Do not mark a request rejected just because an immediate search returns no
result. Resolve the GitHub outcome first. Retries of pending submissions do not
create another issue.

The endpoint enforces per-browser and global rate limits. Anonymous browsing
and voting do not establish one vote per person. If stricter assurance is needed,
add a server-verified challenge or authenticated voting.
