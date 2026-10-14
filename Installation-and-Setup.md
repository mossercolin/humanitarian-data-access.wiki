# Installation and Setup

[Home](https://github.com/mossercolin/humanitarian-data-access/wiki/Home) / Installation and Setup

This guide explains how to obtain **HDA v0.4.1**, check that its commands can start, and optionally connect its Skill to an existing agent environment.

**There is no HDA app installer or `pip install` step in this release.** You download the published source files and run them with Python. The release requires **Python 3.9 or newer**, uses only the Python standard library, and needs network access for live source queries. [Published requirements](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#requirements).

## Choose the right path

| Your situation | Start with |
| --- | --- |
| You want to understand HDA without installing software | [Home](https://github.com/mossercolin/humanitarian-data-access/wiki/Home) and [Start With a Question](https://github.com/mossercolin/humanitarian-data-access/wiki/Start-With-a-Question). |
| A technical colleague will configure it for you | Give them this page and [Using HDA With AI](https://github.com/mossercolin/humanitarian-data-access/wiki/Using-HDA-With-AI). |
| You want to run commands on macOS or Linux | Download the release, then follow the POSIX-shell steps below. |
| You want to try direct commands on Windows | Read the Windows qualification before using the PowerShell equivalents. |
| You already use OpenClaw | Install the product first, then follow the optional Skill integration section. |

**Verification boundary:** these instructions distinguish the release's documented commands from operating-system guidance. This documentation preparation did not perform fresh macOS, Linux-distribution, Windows, or OpenClaw installation trials. Windows-specific HDA setup was not demonstrated in the supplied baseline. Do not interpret the examples as a tested operating-system compatibility matrix.

## 1. Make sure Python is available

Python is the program that runs HDA's `.py` files. If an organization manages your computer, use its approved installation process.

On **macOS or Linux**, open a terminal and enter:

```sh
python3 --version
```

On **Windows**, open PowerShell and enter:

```powershell
python --version
```

The output should identify Python 3 and a version at least as new as 3.9. The compatibility floor is not a recommendation to install an old interpreter: choose a currently supported Python release appropriate for your environment. The Python project maintains the [version-support table](https://devguide.python.org/versions/).

When Python is absent, use the [official downloads](https://www.python.org/downloads/) and the instructions for [macOS](https://docs.python.org/3/using/mac.html), [Windows](https://docs.python.org/3/using/windows.html), or [Unix platforms](https://docs.python.org/3/using/unix.html). Linux installations depend on the distribution and administrator policy; this guide does not prescribe a universal package-manager command.

On macOS, follow the official installer's certificate setup where applicable. Do not alter Apple's own Python installation. On Windows, a `python` command may lead to a store or installation manager before a usable interpreter exists; follow the official instructions rather than treating that as an HDA error.

## 2. Download the published release, not an arbitrary file

Open the [HDA v0.4.1 release page](https://github.com/mossercolin/humanitarian-data-access/releases/tag/v0.4.1). Under **Assets**, select **Source code (zip)**. GitHub supplies source archives for release tags; these are different from optional separately uploaded release assets. [GitHub release documentation](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases).

From the repository homepage, the **Releases** section on the right is another way to reach a release. This cropped screenshot shows the public HDA repository as supplied on 14 October 2026; the release label and relative timestamp are historical, not a live status display.

![The public HDA repository's Releases section, showing the v0.4.1 release link and a Latest badge on 14 October 2026.](https://raw.githubusercontent.com/wiki/mossercolin/humanitarian-data-access/assets/github-release-location.png)

Extract the ZIP before running commands. Keep the whole product directory together: do not download only `hda_unhcr.py` and omit the shared module or registry.

For the commands below, place the extracted folder in your **home directory** and name it `HDA-v0.4.1`. If that name already exists, keep it intact and use another empty destination, adjusting the path in the commands. A computer's home directory is your user folder, not the Desktop or the `Home` page of this Wiki.

The product root should contain `README.md`, `source_registry.json`, the Python files, and a `skill` folder. If all of those are inside another nested folder, that inner folder is the product root. The [distribution list](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/DISTRIBUTION.md) defines the release's 24 product files.

## 3. Set the product location

A terminal is a window where you type commands. Enter each command, then press Enter. Copy the commands themselves, not the surrounding explanation. No administrator or `sudo` command is needed for the HDA steps below.

### macOS or Linux: POSIX-shell example

```sh
cd "$HOME/HDA-v0.4.1"
export HDA_ROOT="$(pwd -P)"
python3 "$HDA_ROOT/hda_unhcr.py" --help
```

The first line enters the folder. The second sets `HDA_ROOT` to its absolute location. The third asks the UNHCR client to show its available commands; it does not query UNHCR.

### Windows: PowerShell equivalents, not an HDA-verified installation

After downloading and extracting the same release into your home directory:

```powershell
Set-Location (Join-Path $HOME "HDA-v0.4.1")
$env:HDA_ROOT = (Get-Location).Path
python "$env:HDA_ROOT\hda_unhcr.py" --help
```

Use the Python command that your verified installation provides; some Windows installations also provide a `py` launcher. Do not mix PowerShell's environment-variable syntax with the POSIX examples. The [official Python Windows guide](https://docs.python.org/3/using/windows.html) explains the available command tools.

These are ordinary Python and PowerShell equivalents for direct CLI use. They do not establish Windows-specific OpenClaw integration, symlink behavior, or complete HDA operation on Windows.

### What success at this step means

You should see usage information for `hda_unhcr.py`, including the `list` and `query` commands. That demonstrates that this command can start in the selected interpreter. It does not demonstrate network access or the availability of all sources. [Actual command parser](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unhcr.py).

The variable set here normally applies to this terminal session and child processes. An independently started agent service needs its own correctly configured execution environment. Do not assume that setting the variable once configures every application on the computer.

## 4. Make one small live request

The release README documents this anonymous verification command. It requests a bounded country-reference result, not a humanitarian population statistic.

macOS or Linux:

```sh
python3 "$HDA_ROOT/hda_unhcr.py" query countries --max-records 1 --stdout-records 1
```

Windows, with the qualifications above:

```powershell
python "$env:HDA_ROOT\hda_unhcr.py" query countries --max-records 1 --stdout-records 1
```

It contacts UNHCR. A successful response is structured text in JSON format, not a graphical window. Look for the source identity `unhcr_refugee_statistics`, the interface identity `unhcr_refugee_stats_v1`, and the result section. Record contents can change and are deliberately not reproduced here as a supposedly permanent expected answer. [README verification command](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#smoke-verification); [client output](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unhcr.py).

Success establishes that this particular request worked at that time in that environment. It is not a test of every HDA client. No additional source credentials are required for this anonymous request.

## 5. Connect the Skill only when you need an AI agent

You can stop after direct CLI setup. An AI agent is optional.

For an **existing OpenClaw workspace**, HDA's README documents exposing the repository-owned Skill through a symlink. A symlink is a filesystem reference to the original directory, avoiding a separate manually maintained copy.

First identify the actual workspace for the agent that should use HDA. Replace the example path below; do not create an unrelated folder and assume it is your agent's workspace.

```sh
export OPENCLAW_WORKSPACE="/absolute/path/to/your/existing/workspace"
```

Confirm that `HDA_ROOT` still points to the extracted product directory and that the workspace path exists. Then use the documented integration:

```sh
mkdir -p "$OPENCLAW_WORKSPACE/skills"
ln -s "$HDA_ROOT/skill/humanitarian-data-access" "$OPENCLAW_WORKSPACE/skills/humanitarian-data-access"
```

Do not overwrite an existing destination. If one already exists, have the operator determine whether it is the intended installation. The canonical Skill remains under the product root alongside the registry and clients. [HDA integration instructions](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#expose-the-agent-skill).

**Current host behavior is separate from the HDA baseline.** OpenClaw's documentation describes path-containment rules for skill discovery. A symlink outside a discovery root may need the operator to authorize the exact target through `skills.load.allowSymlinkTargets`. Its documentation also describes environment injection and sandbox differences. Consult the [current OpenClaw Skill documentation](https://docs.openclaw.ai/tools/skills) for that host configuration; this Wiki does not claim that an external symlink or a terminal export alone is sufficient on every installation.

The agent's actual execution environment must see the intended `HDA_ROOT`, its registry and clients, Python, and the required network access. Do not silently switch to a different product copy to make a check pass. Windows-native agent integration is not demonstrated by the POSIX symlink example.

For a first non-network agent check, ask:

> Locate the configured HDA product root. Confirm that its registry and UNHCR client resolve beneath it, then read the client's help. Do not make a live data request yet. Tell me whether the installation binding is available.

Once that succeeds, an explicitly requested small live query can check the connected workflow. The [HDA Skill](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md) is the authority for how the consuming agent should route requests and present evidence.

## 6. Configure only the sources you actually need

Many implemented routes are anonymous. HAPI queries require a non-secret application identifier, supplied through `HDA_HAPI_APP_IDENTIFIER`, `HMCP_HDX_APP_ID`, or the supported existing OpenClaw configuration. `hda_hapi.py list` does not require that query identifier, but it does contact the live service description. [HAPI client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_hapi.py).

The [official HAPI documentation](https://hdx-hapi.readthedocs.io/) explains the publisher's identification arrangement. Do not invent an identifier or distribute someone else's configuration. Other registry entries may require credentials and may still lack an implemented access-ready client. Obtaining credentials alone does not turn a catalog entry into a working HDA feature.

## Saving results and finding help

Routine query results go to standard output - the text a terminal or calling agent receives. They are not automatically saved. Some clients support `--output`; the local CSV query uses `--output-dir` with specific conditions. Do not assume one saving option works everywhere. Existing destinations are not replaced by default. [Output behavior](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md).

For the exact options of a command:

```sh
python3 "$HDA_ROOT/hda_unhcr.py" query --help
```

Global options can have different positions from subcommand options. For example, in this client, `--timeout` comes before `query`:

```sh
python3 "$HDA_ROOT/hda_unhcr.py" --timeout 30 query countries --max-records 1 --stdout-records 1
```

A timeout controls socket connection or read inactivity, not a guaranteed total deadline. [CLI parser](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unhcr.py); [timeout contract](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md).

## Troubleshooting without guesswork

| Symptom | What to check first |
| --- | --- |
| `python3` or `python` is not found | Confirm Python installation and the command for your operating system. Reopen the terminal after an installer changes its environment. |
| Python cannot open an HDA file | Check the extracted product root and filename. Do not run inside the compressed ZIP. |
| The help command works but the live request fails | Read the actual network error. Check connectivity, access policy, and the selected publisher; local startup did not test them. |
| The agent cannot find `HDA_ROOT` | Configure the environment in the process or sandbox that actually runs the client, not merely in an unrelated terminal. |
| OpenClaw does not discover the Skill | Check the selected workspace, existing same-name skills, and current host symlink/path rules. Do not copy the entire project into the skills directory. |
| `unrecognized arguments` | Read this client's `--help` and the subcommand's help. Do not assume all clients share an option order. |
| Certificate verification fails | Repair the relevant Python/organizational certificate setup. Do not disable certificate or hostname verification. |
| `output_limit_exceeded=true` | The operation may have succeeded while omitting bulk output. Read the envelope; reduce the displayed records where supported. |
| No records are returned | Preserve the exact query and access scope. This is not proof that no data exist. |
| An output path already exists | Choose a new path, or deliberately use `--force` only when you intend replacement. |

If the first check does not identify the problem, preserve the short error message and stop guessing. An issue report can include the release, operating system, Python version, exact command with sensitive values removed, and the error. Never post credentials, private paths, or operationally sensitive datasets to the [public issue tracker](https://github.com/mossercolin/humanitarian-data-access/issues).

## Updating later

Download another published release into a separate product directory. Keep user-created data outside the product directory where practical. Review its release notes, point the execution environment and Skill integration to the intended version, and make one appropriate check. The main development branch can move independently of a release; this guide's examples are tied to v0.4.1. [Releases](https://github.com/mossercolin/humanitarian-data-access/releases).

**Continue:** [Start With a Question](https://github.com/mossercolin/humanitarian-data-access/wiki/Start-With-a-Question), or read the [Development History](https://github.com/mossercolin/humanitarian-data-access/wiki/Development-History).
