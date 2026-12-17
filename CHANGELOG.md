# Changelog

All notable changes to the CodeRover desktop app are documented here.

## v0.8.2

**Added**

- Streaming composer keyboard shortcuts.
- Animated live reasoning and active tool indicators.
- Distinct icons for parallel agents, sub-agents, completed sub-agents, and MCP file tools.
- Search icon for the MCP registry.
- Loading, retry, and clear-filter states in the review interface.
- Accessibility labels for approval and review controls.

**Improved**

- Hardened review fixes and progress reporting.
- Improved approval cleanup and rejected-approval handling.
- Improved shell option highlighting and status precedence.
- Refined chat timeline spacing, typography, widths, and disclosure controls.
- Improved nested sub-agent content layout.
- Improved steering status visibility and review usability.
- Refined the chat/review presentation.

**Fixed**

- OAuth URL hardening.
- Stale approval cleanup.
- MCP file-tool icon handling.
- Review issue filtering and loading behavior.
- Streaming and status-related UI edge cases.

## v0.8.1

**Performance**

- Skip ignored dependency, build, and cache directories before traversing them or registering file watchers, including node_modules, build, and target.
- Expand default exclusions for additional language ecosystems and tooling caches.
- Process startup repository indexing sequentially to reduce competing CPU and disk activity.
- Stream files into the text index instead of retaining the entire repository’s contents in memory.
- Coalesce pending semantic-index updates and process them in small background batches.
- Batch incremental text, symbol, and dependency-graph updates to reduce repeated index commits.
- Apply ignored-directory pruning and file-size limits to dependency-graph builds.

**Reliability**

- Compute semantic embeddings outside index write locks so inference does not block normal text updates.
- Reject stale embedding results after files are edited, deleted, or reindexed.
- Preserve pending semantic-index work across backend restarts.
- Remove outdated index entries when files become unreadable, oversized, or no longer contain declarations.
- Serialize symbol and graph writes to prevent overlapping in-process writers.
- Preserve Git branch-switch detection while excluding recursive watches beneath .git.

## v0.8.0

**Improvements**
- Group sub-agent tool calls into independently collapsible sections with elapsed-time summaries.
- Refresh CodeRover branding across the app, splash screen, desktop icons, and favicons.
- Reuse the shared CodeRover icon in chat avatars, with a simplified working animation that respects reduced-motion preferences.
- Improve review status and risk badge visibility in dark mode.

**Performance and reliability**
- Bound streaming buffers and history processing across client and server paths.
- Reduce repeated work during streamed Markdown rendering and editor updates.
- Release repository watchers, indexes, terminal sessions, and resolver caches when repositories are removed.
- Preserve terminal sessions across theme changes.
- Add timeouts and cleanup for backend processes.
- Improve Copilot routing fallback.

## v0.7.0

**Features**

- GitHub pull request review inbox: GitHub device authorization with per-user credentials, remote PR browsing, AI analysis, inline comment drafts, and review submission.
- OAuth for remote MCP servers: OAuth discovery, PKCE authorization, and in-memory token lifecycle, with configuration and authorization controls.
- MCP tool catalog discovery: Paginated browsing, server filtering, and on-demand schemas for large catalogs.
- Relative timestamps in the chat list: Last-updated time under each chat title, falling back to creation time.
- Filenames in tool call rows: Base names shown in rows, with full paths kept in tooltips and expanded details.

**Fixes and Improvements**
- Shell network approval: Private and loopback targets require explicit approval for each execution. Command deny rules and hard blocks for metadata addresses and Docker sockets are preserved.
- Stalled and incomplete turns: Silent streams time out, stream errors are reported, failed or stopped turns are displayed, and an error is emitted when turn preparation yields no result.
- Safer compaction for large inputs: Oversized transcripts are summarized in bounded chunks without truncating tool results. History budgets are validated, and only snapshotted rows are archived before pruning.
- Chat session indicators: Idle and running indicators are centered with session details.

## v0.6.0

**Code Review**

- Diff-focused reviews across all depths: Lite, Medium, and Full review changed lines; surrounding code and callers provide read-only context rather than additional review targets.
- Added file selection for working-tree reviews.
- Added review walkthroughs with change summaries, per-file summaries, risk levels, and context-file visibility.
- Added explicit skipped-file reporting for unsupported or irrelevant changes, including binaries, generated files, lockfiles, and whitespace-only edits.
- Improved finding validation, changed-line anchoring, and duplicate filtering.
- Refreshed review progress displays and finding presentation.

**Coding Agent**

- Added session reference workspaces so registered reference paths, purposes, and scope constraints remain available across compaction and delegation.
- References are chat-scoped and revision-checked.
- Stored in memory; expire after 12 idle hours or a backend restart.
- Registration does not grant filesystem access.
- Improved preservation of user-provided paths and edit restrictions during conversation summarization.
- Refreshed existing goals, todos, pinned notes, and preferences at model-call boundaries for main and delegated runs - without a requirement-extraction model call.
- Isolated child-agent scratchpads and restricted child access to parent-state writers.
- Prevented automatic pre-response retries after a run has started executing tools.
- Made durable-context loading failures visible instead of silently omitting context.

**Tool Execution and Permissions**

- Added resource-aware tool scheduling:
  - Independent reads can execute concurrently.
  - Conflicting mutations execute in order.
  - Mutations in separate, non-overlapping workspaces can proceed independently.
  - Shell and unclassified operations default to exclusive execution.
- Background commands retain scheduling protection until their processes exit, including after tool timeouts.
- Added an explicit workspace-service option for long-running development servers and watchers.
- Preserved output-reading and stop controls while other operations are waiting.
- Improved approved access outside the working workspace, separating read approvals from mutation approvals.
- Preserved approval modes in fallback workspaces and tightened isolated-worktree write boundaries.

**Chat Experience**

- Large pasted text is automatically converted into a text attachment.
- Added attachment-only drafts, including support in send, queue, and steering flows.
- Applied shared attachment-count limits across uploaded files and referenced paths.
- User messages now render Markdown with improved wrapping.
- Replaced static chat icons with status dots while retaining working indicators.

**Fixes and Maintenance**

- Fixed Lucene clause-limit failures in large code-graph and wildcard-import lookups.

## v0.5.0

- Slash commands: Added built-in commands (/help, /compact, /clear, /init, /memory) and support for custom prompt files, arguments, and command metadata.
- Automatic project memory: Agents can save and use persistent per-project notes, with a /memory viewer.
- Artifacts and turn diffs: Tool outputs can be browsed as chat artifacts; turn-level file snapshots can be reviewed with privacy and ownership safeguards. Diff viewing now uses Monaco, with improved panel layout.
- Improved chat activity: Combined artifacts, tasks, and changed files into an activity bar, with clearer running-chat indicators and status details.
- Richer Markdown: Added Mermaid diagrams and KaTeX math rendering.
- Bug fixes and improvements

## v0.4.0

**Added**
- GitHub Copilot subscription support with device-flow sign-in, model-catalog synchronization, and Fusion automatic routing.
- Model-specific Copilot API routing for Chat Completions, Responses, and Anthropic Messages.
- Display of Fusion’s selected model.
- Browser tools for navigation, screenshots, clicking, typing, and console inspection.
- Visual image-file reads attached to model conversations.
- Local secrets management with global/workspace scopes, dotenv import, shell environment injection, and tool-result redaction.
- Optional .coderover/environment.yaml configuration for setup commands, environment variables, and named run commands.
- Git tools for commits, branch creation, pushes, PR creation, PR comments, and PR inspection; publishing operations use approval prompts.
- Generic oversized tool-result spilling to per-chat session-state files.

**Improved**
- Delegation guidance for focused sub-agents and independent parallel tasks.
- Settings for Copilot and secrets.
- Copilot credential refresh and model endpoint selection.
- Conversation-summary scheduling and utility-model selection.
- Windows icon visibility

## v0.3.0

- Added persistent shell and richer chat timelines. Shell execution persists across calls, and chat shows clearer tool activity.
- Added Context budgeting: context usage advisor and in-turn compaction.
- Auto model router and the decisions routing client were reworked, and provider/model forms were updated.
- Chat mode persists across new conversations, the scroll-to-bottom button is anchored above the composer, reasoning block spacing is fixed, and timestamps and token usage are shown.
- Tool activity labels and web icons were improved.
- Agent runtime - Turn preparation, finalization, and timeline recording were refactored. Sub-agent runs and edit verification were updated.
- Bug fixes and improvements

## v0.2.0

- Improved chat composer controls
- Added per chat agent todo tracking
- Added per turn Auto model routing using cost and capability tiers.
- Added support 272k Auto context targets and manual Standard/Full budgets
- Added MCP server integration and runtime controls
- Added support for workspace instructions, custom agents, skills, prompts, and hooks
- Added isolated parallel chats with Git worktrees and checkpoint restoration
- Bug fixes and improvements

## v0.1.0

First public release.

- AI coding agent as a native desktop app for **Windows, macOS, and Linux**.
- Local-first: your code and the commands the agent runs stay on your machine.
- Bring-your-own-key - connect Anthropic, OpenAI, any OpenAI-compatible provider, or a local model via Ollama.
- Built-in auto-updates on Windows and macOS.
