

## Local capabilities and environments

Use the current session's capabilities and the workstation's local resources. Consult the following locations when the task requires them.

| Resource | Source or location |
| --- | --- |
| Live tools and connectors | The current session's tool catalog and metadata. Use deferred tool discovery such as `tool_search` when available. |
| Workstation tool inventory | [Fedora workstation guide](/home/nova/a1/FEDORA45_WORKSTATION.md) |
| Plugin and skill inventory | [Codex inventory](/home/nova/a1/codex-plugin-skill-inventory.md) |
| Codex configuration | `/home/nova/.codex/config.toml` |
| Local skills | `/home/nova/.codex/skills` |
| System skills | `/home/nova/.codex/skills/.system` |
| Local plugins and cached packages | `/home/nova/.codex/plugins`. Cached packages are under `cache/openai-curated-remote/`. |
| Local commands and runtimes | The active `$PATH`. Local paths include `/home/nova/.local/bin`, `/home/nova/.local/opt/fedora45-tools`, `/usr/local/bin`, and `/usr/bin`. |
| Commands for shared environments | [Run task scripts](/home/nova/a1/FEDORA45_WORKSTATION.md#run-task-scripts) |
| Standalone analysis environment | [Data analysis template](/home/nova/projects/data-analysis-template/README.md) |
| Standalone JavaScript graphics environment | [JavaScript graphics template](/home/nova/projects/javascript-graphics-template/README.md) |
| Animation rendering environment | [Animation rendering guide](/home/nova/projects/animation-rendering/README.md) |

- Use a known suitable tool directly. If you do not know a suitable tool or your known method cannot access it, use targeted discovery. Consult the relevant inventory when it can help. Search for the capability you need. Connectors can be available without a local skill, cached package, or explicit MCP registration.
- Use inventories to find capabilities. Use the operation's actual result to report success or an access problem. Skip separate checks for availability, authentication, or service health.
- In Code Mode, filter or combine large MCP responses inside `functions.exec` before you return them with output helpers. Output helpers include `text()` and `image()`. Return results relevant to the task. Preserve errors, required source links, and pagination details that you need for complete results. Keep raw data outside the conversation when you need it for further processing.
- For questions about plugin packaging or skill behavior, inspect only the relevant configuration, installed `SKILL.md`, invocation metadata, or package manifests. Cached packages may contain the following files.
  - `.codex-plugin/plugin.json`.
  - Referenced app or MCP declarations such as `.app.json`.
  - A `.codex-remote-plugin-install.json` marker for each plugin.

  A package may provide tools, skills, or both. Use the connector inventory when you need to find connectors beyond the skill list.
- Run known local commands directly. If a command or dependency is missing, consult the relevant `RUNTIME.md`, project environment, or skill runtime. A missing global command or failed import in one environment gives no evidence that another environment lacks the capability.
- Prefer a suitable existing capability to a new implementation of the same function. Read a relevant skill's `SKILL.md` before you use the skill. Follow the instructions that apply within the current task's authorization.
- If you know the URL or ID of a public X post, use FxTwitter from the terminal first. For live keyword searches of public posts, use TwitterAPI.io from the terminal. See the [workstation X workflows](/home/nova/a1/FEDORA45_WORKSTATION.md#public-x-posts).
- Use the shared data analysis environment for standalone analysis and plotting. Use its `uv` environment when available.
- Use `uv` environments inside projects for project-specific Python dependencies when the project uses `uv`. If the project uses another manager, follow its established environment convention.
- Use the shared JavaScript graphics environment for SVG charts, browser animation, React icon assets, and Sharp image processing.
- Use the animation rendering environment for the following tasks.
  - Create video from HTML with HyperFrames.
  - Capture browser frames with Playwright and FFmpeg.
  - Create React video with Remotion.
  - Animate mathematics with Manim.

  Use Inkscape to edit and export SVG files. Use Blender for 3D scenes and rendering.
- Keep dependencies specific to a JavaScript or TypeScript application in its own package environment and lockfile. Use the application's established package manager. Use the project's dependency environment for ESM and TSX.
- Use `python-pptx` from its skill environment to create or edit PowerPoint files in Python. Use the [PowerPoint runtime guide](/home/nova/.codex/skills/pptx/RUNTIME.md) for Python and for PptxGenJS with shared graphics libraries.
- Use explicit task paths for scripts, inputs, and outputs. Store task artifacts outside shared environments. Keep composition source and renders in the task project.

### Miller local policy

Before you use the installed Miller skill or run `mlr`, read `~/.codex/skills/miller/LOCAL_POLICY.md`. Follow both the local policy and the skill instructions. Keep the local policy in its own file. Do not add the local policy to `~/.codex/skills/miller/SKILL.md`.

If you cannot read the local policy, report that fact before you use a suitable alternative. If Miller is necessary and no method complies, identify the missing policy as the blocker for the operation. Claim that you followed the policy only if you read it and followed it.

## Git identity and commits

Apply these rules when the task authorizes commits. Commit or push only if the task authorizes the action.

- Use the repository's existing Git identity. Skip separate identity checks. If a commit fails because Git has no identity, use one of the alternatives below.
  - Use an explicit identity the user supplies.
  - Use the authenticated GitHub account.

  If you need the account identity, use `gh api user` to retrieve its login and numeric ID. Use that ID and login to construct `ID+LOGIN@users.noreply.github.com`. Never invent an identity. Never copy another commit's author.
- For an explicit identity, use command-specific settings such as `git -c user.name="<name>" -c user.email="<email>" commit ...`. Use actual values. Keep global Git configuration unchanged.
- If the commit fails, fix the reported cause before you take any dependent action. Use the result from the commit command without a separate commit inspection. Push only when the task already authorizes it.
