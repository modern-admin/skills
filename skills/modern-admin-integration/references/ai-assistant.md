# Modern Admin chat, cards and reports

Check the installed Nest, React and core versions together. These tools run
inside Modern Admin's chat worker. Installing a coding skill does not register them.

## Wire and verify a turn

- Supply `configStore`, `aiTaskStore` and `aiAssistant`. Check [queue setup](auth-and-infra.md)
  for the async flags. Use durable stores for history and downloaded reports.
  The built-in React widget includes the A2UI renderer. Rebuild stale standalone
  assets if the API returns cards but the UI only shows text.
- Use a signed-in session. `aiAssistant.chatRoles` controls access to chat,
  `aiAssistant.manageRoles` controls settings and top-level `dashboardRoles`
  controls shared edits. An empty chat role list allows every signed-in role.
  For changing roles or tenant claims, implement `resolveCurrentAdmin(userId)`
  on `aiAssistant`. Return the current principal or `null` to deny execution.
  The default snapshot contains only ID, role and email.
- Give each new turn a UUID v7 `requestId`. Reuse it for retries only. Keep
  `conversationId` stable. External workers call `runChatJob(data, willRetry)`
  with `true` only if another attempt will follow a failure. Poll the returned
  task ID until `succeeded`, `failed` or `cancelled`. Ignore late replies from
  a chat the user has left.

## Choose the output

- For records use `describe_resource` and `query_resource` with an allowed
  `list`, `show` or `search` action. For trends inspect `describe_dashboard_resource`
  and call `query_series`. Verify tenant scope separately for analytics.
  Keep SQL disabled unless the host enforces read-only, scoped access and the
  role has `__sql__:execute`.
- Use `present_ui({ blocks })` for `summary`, `steps`, `notice`, `metric`, `table`,
  `chart`, `choice` or `form`. Use the exact returned columns and a `sourceId`
  from this turn for data cards. Never invent chart points or reuse a source
  from chat history. At most eight blocks per turn, including attachments,
  and only one form or choice.
- For a downloadable report call `write_markdown({ filename, content, table })`.
  Use a unique plain `.md` filename and Markdown without an outer code fence.
  Optional `table: { sourceId, columns }` appends up to eight distinct scalar
  columns from a complete, nonempty result. Narrow partial queries first.
  The combined limit is 10 MiB of UTF-8 per reply, including generated tables.
  Download the saved text locally as `text/markdown`. No upload provider or
  public link is needed.
- For an HTML document or slide deck, use `create_presentation`. Use
  `get_document` to reopen a document and revise it with prior context in the
  same conversation. Only authorized query results from the current turn can
  supply data for new charts and tables. The React widget previews the
  document and supports HTML downloads and printing. Use
  `renderAssistantDocument` from `@modern-admin/documents` in custom clients
  that render `presentation` in the assistant task output.
- In organization mode the worker rechecks membership. History, documents
  and jobs use the verified tenant and `tenancy.namespace`. Keep the same
  namespace on every replica. SQL tools and dashboard mutations are
  unavailable in tenant-scoped chat.
- For shared dashboard edits follow the `modern-admin-dashboard` skill.
  A successful job can expose `output.dashboardReview`. The user must review
  the private draft and approve it before the shared layout changes.

## Custom client checks

Render `output.presentation.messages` with the matching catalog and read
typed data from `output.presentation.blocks`. Form replies are chat turns.
Use `assistantAnswerText` from core with one string array per field. Preserve
the transcript, append the exact assistant text and generated user reply,
and include `answer: { taskId, values }` referencing the original prompt in
the same conversation. Never ask for secrets. Test a forged selection, a
viewer denied edits and a UTF-8 download after reopening chat history.
