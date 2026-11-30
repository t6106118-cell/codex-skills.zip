# Fedora 45 workstation guide

Use this guide to find the active runtime and configuration. See
[RESTORE_STATE.md](RESTORE_STATE.md) for current maintenance state and the
[Codex inventory](codex-plugin-skill-inventory.md) for skills, plugins and MCP.

## Everyday use

| Task | Command or location |
| --- | --- |
| Codex terminal | `codex` in a login Bash shell |
| Projects | `/home/nova/projects` |
| Login browser | `google-chrome` |
| Agent browser | `browseros-neo`, launched manually when needed |
| Editor | `code` |
| Search | `rg`, `fd`, `fzf` |
| History and navigation | `Ctrl+R` for shared searchable history, `Ctrl+T` for files, `Alt+C` for directories |
| Privileged commands | `sudo -n COMMAND` |
| Telegram | Telegram Desktop at `~/.local/opt/telegram-desktop/Telegram`. For public channels use the [terminal preview workflow](/home/nova/projects/web-retrieval/README.md#search-public-telegram-channel-posts). |
| Terminal font | Iosevka Term Medium Oblique, 12 pt in Ptyxis and 16 CSS px in VS Code. See [Ptyxis font](ptyxis-font.md). |

In VS Code, choose **Codex CLI** from the terminal profile menu to start Codex
in the open workspace. **Python: Select Interpreter** can find the shared
data-analysis and web-retrieval environments. For notebooks, choose
**Python (Data Analysis)** from the kernel picker.

## Proxy and browser control

Xray runs as a lingering systemd user service. It reads the selected profile
from `~/xr/active.json`. `proxy use cf` or `proxy use b` changes the selection
and restarts the service. `proxy status` reports the selected profile and service
state. The `b2.json` alternate profile uses port `10809`.

| Local endpoint | Consumer |
| --- | --- |
| `127.0.0.1:10810` | Xray HTTP proxy for HTTP/HTTPS, including the BrowserOS launcher |
| `127.0.0.1:10808` | Xray SOCKS proxy |
| `127.0.0.1:9010/mcp` | BrowserOS native MCP |
| `127.0.0.1:9111` | Chrome DevTools Protocol for BrowserOS, used by the DevTools CLI and MCP |

Bash, GNOME, DNF, npm, VS Code and proxy-aware Node applications use the
configured proxy defaults. Loopback traffic bypasses the proxy. The relevant
records are `~/.config/environment.d/20-proxy.conf`,
`~/.bashrc.d/20-proxy.sh`, `/etc/dnf/dnf.conf`, `~/.npmrc`,
`~/.config/Code/User/settings.json` and GNOME Network Proxy settings.
Applications that ignore these settings connect directly.

The Neo launcher loads the [Surf extension](/home/nova/.codex/skills/surf/RUNTIME.md)
and lets BrowserOS choose its saved DevTools port. If Neo is needed and closed,
ask the user to open it. The `FedoraWorkstation` firewall zone rejects inbound
TCP 9010–9011 on Wi-Fi while the clients use loopback.

## Public X posts

When you know the URL or ID of a public post, use FxTwitter from the terminal.
The [deep-x-research skill](/home/nova/.codex/skills/deep-x-research/SKILL.md#read-a-known-public-post)
gives the `curl` command with `--noproxy api.fxtwitter.com`.

For live keyword searches of public posts, use TwitterAPI.io from the terminal.

1. Read the key from `/home/nova/a1/twitterapi.md` without printing it.
2. Send a `GET` request to `https://api.twitterapi.io/twitter/tweet/advanced_search`.
   Send the key in the `X-API-Key` header and pass the URL-encoded `query`
   and `queryType=Latest`.
3. If you need more results and `has_next_page` is true, pass the returned
   `next_cursor` as `cursor` in the next request.

The JSON includes posts with text, author, timestamp, and URL. The API bills
per result and applies a minimum charge per request.

## Development environments

| Environment | Use and dependency management |
| --- | --- |
| `~/projects/data-analysis-template` | Scientific Python, statistics, network analysis, SQL, GIS, and plotting. Includes headless Altair export and Matplotlib helpers for styled text, fonts, palettes, and arrows. [Plotting and export guide](/home/nova/projects/data-analysis-template/README.md) |
| `~/projects/web-retrieval` | Standalone web retrieval tools. Use its `uv` project and lockfile. [Retrieval workflows](/home/nova/projects/web-retrieval/README.md) |
| `~/projects/javascript-graphics-template` | D3, React, ECharts, Observable Plot, AntV Infographic, Motion, Anime.js, GSAP, Three.js, SVGO and Sharp. See the [SVG and motion workflows](/home/nova/projects/javascript-graphics-template/README.md). |
| `~/projects/animation-rendering` | HyperFrames, Playwright and Remotion under npm, plus Manim and Typst in a separate Python 3.14 `uv` project. See the [animation rendering guide](/home/nova/projects/animation-rendering/README.md). |
| `~/projects/gephi-lite` | Local graph app and libraries. See the [Gephi Lite state](/home/nova/projects/gephi-lite/CURRENT_STATE.md) for builds, browser tests and preview. |
| `~/.codex/skills/pptx` | Skill-local Python and Node for PowerPoint. See the [runtime guide](/home/nova/.codex/skills/pptx/RUNTIME.md). |
| `~/.local/share/diagram-design` | Skill-local Python and Chromium for diagram export. See the [runtime guide](/home/nova/.codex/skills/diagram-design/RUNTIME.md). |

Generate graph files in task directories. Hosted Gephi Lite accepts graph
formats such as GEXF and GraphML. When exporting app settings in workspace
JSON, use the format version from the target application.

### Run task scripts

For standalone Python analysis, run the task's script with the shared
analysis environment when `uv` is available.

```bash
uv run --project /home/nova/projects/data-analysis-template python /absolute/task/script.py
```

For standalone CommonJS graphics scripts, use the shared graphics modules.

```bash
NODE_PATH=/home/nova/projects/javascript-graphics-template/node_modules node /absolute/task/script.cjs
```

Native ESM imports ignore `NODE_PATH`. Use the task's package environment for
ESM and TSX. See [shared Node runtime](/home/nova/projects/javascript-graphics-template/README.md#shared-node-runtime)
for restoration and [shared graphics packages](/home/nova/.codex/skills/pptx/RUNTIME.md#shared-graphics-packages-on-this-workstation)
for the combined module path with PptxGenJS.

For Python PowerPoint scripts, import `python-pptx` as `pptx`. Use the
skill's interpreter.

```bash
/home/nova/.codex/skills/pptx/.venv/bin/python /absolute/task/script.py
```

The skill specifies the Python dependencies in `pyproject.toml` and
`uv.lock`. See the [PowerPoint Python runtime](/home/nova/.codex/skills/pptx/RUNTIME.md#python)
for restoration.

For HyperFrames, Playwright and FFmpeg, Remotion, Manim, Inkscape, or Blender
commands, see [Start a task](/home/nova/projects/animation-rendering/README.md#start-a-task).

## Installed tools

| Area | Main commands and runtimes |
| --- | --- |
| Development | Git, Git LFS, `gh`, GCC/G++, CMake, Ninja, Meson, Make, Just, Rust/Cargo, Go, Python/uv, Node/npm, Bun, Deno |
| Structured data | `jq`, `yq`, `jc`, `xmlstarlet`, `htmlq`, `mlr`. Read [Miller local policy](/home/nova/.codex/skills/miller/LOCAL_POLICY.md) before using `mlr`. |
| Repository maintenance | `actionlint`, `zizmor`, `git-sizer`, `scc`, `tombi`, `watchexec`, `lychee`, `gitleaks`, `trivy`, `git filter-repo`, `delta`, `difft` |
| Documents | LibreOffice, AnyDoc, PDF Inspector, Pandoc, WeasyPrint, QPDF, Poppler, Ghostscript |
| OCR and TeX | OCRmyPDF, Tesseract `eng` and `fas`, XeLaTeX, XePersian and `dvisvgm` |
| Graphics | Inkscape, Blender, Inter fonts, ImageMagick, ExifTool, Graphviz, `mmdc`, `markmap`, Satty and the Statechart and Diagram Design runtimes |
| Media | Full RPM Fusion FFmpeg and VLC codecs, GStreamer plugins, `yt-dlp`, `mediainfo` |
| Analysis and transfer | R/ggplot2, PostgreSQL client `psql`, `rclone`, Google Scholar CLI |
| Containers and diagnostics | Podman, Toolbx, Skopeo, systemd and standard Fedora process, storage and networking utilities |

User-local commands are in `~/.local/bin`. The managed release/tool roots are
under `~/.local/opt/fedora45-tools`. The [release manifest](release-tools-installed.json)
records artifact paths and digests. Install or restore a runtime using its skill
`RUNTIME.md` when there is one. The AnyDoc package archive and the AnyDoc and
PDF Inspector sources and locks are retained for restoration.

The `mmdc` launcher uses the installed Google Chrome unless
`PUPPETEER_EXECUTABLE_PATH` is set. Use `mmdc -i diagram.mmd -o diagram.png`
for local Mermaid rendering. `markmap` from `@markmap/cli` generates
self-contained interactive HTML from Markdown. See [Markmap runtime](/home/nova/.codex/skills/mindmap/RUNTIME.md).
