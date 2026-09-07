xemu inherits QEMU's build system, meaning that Meson is orchestrated by a top-level POSIX shell `configure` script rather than running independently. Because of this architecture, opening xemu directly as a native Meson project in CLion will bypass required submodule, dependency, and configuration steps.

Instead, the supported workflow is to configure and build xemu normally via the terminal, generate a root-anchored Compilation Database (`compile_commands.json`), and load that into CLion.

---

## Prerequisites

Build xemu from your terminal using the normal steps documented on the https://xemu.app website.

---

## Normalize the Compilation Database

Meson outputs `compile_commands.json` into the `build/` directory with commands and file paths relative to `build/`. When CLion opens this file directly, it treats the repository root as external and compiler-probing commands fail.

To fix this, run [this workspace helper script](https://github.com/abaire/xemu-util-scripts/raw/refs/heads/main/root_compilation_db.py) from the repository root:

```bash
python3 root_compilation_db.py

```

This script:

* Pre-indexes files generated within `build/` (e.g., QAPI and trace sources).
* Converts relative compiler flags (such as `-I`, `-iquote`, `-isystem`, and `-c`) to absolute paths so compiler probing succeeds from any working directory.
* Repoints the compilation database `directory` entries to your repository root.
* Emits a valid `compile_commands.json` directly into the repository root.

---

## Open the Project in CLion

1. Open CLion.
2. Select **File $\rightarrow$ Open...**.
3. Select the `compile_commands.json` located directly in the **root repository folder** (not the one in `build/`).
4. When prompted, select **Open as Project**.
5. Wait for CLion to parse the commands and initialize code insight.

---

## Prevent CPU Throttling and Runaway Indexing

Because xemu contains large third-party vendor directories, sysroots, and build artifacts, CLion's workspace indexer (`workspaceModel.core.fileIndex.impl`) will consume high CPU resources if left unchecked.

Configure directory exclusions to prevent this:

1. **Exclude `macos-libs/` (macOS builds):**
* In the **Project Tool Window** (`Cmd+1` / `Alt+1`), locate `macos-libs/`.
* Right-click $\rightarrow$ **Mark Directory as $\rightarrow$ Excluded**.


2. **Exclude Third-Party `subprojects/`:**
* Expand `subprojects/`.
* Right-click large third-party libraries (e.g., `curl-8.12.1`, `xxHash-0.8.3`) $\rightarrow$ **Mark Directory as $\rightarrow$ Excluded**.


3. **Exclude `build/` while preserving generated sources:**
* Right-click `build/` $\rightarrow$ **Mark Directory as $\rightarrow$ Excluded**.
* Expand `build/` in the tree.
* Locate any folders containing generated source files referenced by the compilation database:
* `build/qapi/`
* `build/data/`


* Right-click each of these folders $\rightarrow$ **Mark Directory as $\rightarrow$ Cancel Exclusion** (or **Sources Root**).


4. **Invalidate Caches:**
* Select **File $\rightarrow$ Invalidate Caches...**.
* Leave default options checked and click **Invalidate and Restart** to flush any stale index trees.



---

## Configure the Build Target

Because Compilation Database projects do not manage build backends automatically, configure CLion to delegate building to `make`:

1. Open **Settings / Preferences** (`Cmd+,` on macOS, `Ctrl+Alt+S` on Linux/Windows).
2. Navigate to **Build, Execution, Deployment $\rightarrow$ Custom Build Targets**.
3. Click the **+** icon to add a new target (e.g., `xemu-make`).
4. In the **Build** row:
* Click the **...** button and then click **+** to add an external tool.
* **Name**: `Run Make`
* **Program**: `make`
* **Arguments**: (leave empty, or specify `-j` arguments as needed)
* **Working directory**: Select your repository root (or `/path/to/xemu/build` if driving the build directory Makefile directly).
* Click **OK**.


5. *(Optional)* In the **Clean** row:
* Set up an external tool pointing to `make` with **Arguments**: `clean` in the same working directory.


6. Click **Apply** and **OK**.

---

## Configure Run and Debug Configurations

To launch and debug the emulator using CLion's visual debugger (GDB/LLDB):

1. Go to **Run $\rightarrow$ Edit Configurations...**.
2. Click **+** in the top-left corner and select **Custom Build Application**.
3. Configure the fields:
* **Name**: `xemu`
* **Target**: Select the custom target created in Step 4 (`xemu-make`).
* **Executable**: Browse to the compiled binary (e.g., `build/qemu-system-i386` or `build/xemu`).
* **Program arguments**: Add any test launch flags (e.g., `-machine xbox ...`).
* **Working directory**: Set to your repository root or test workspace directory.


4. Under the **Before launch** list at the bottom:
* Ensure `Build "xemu-make"` is present so changes recompile automatically before launching.


5. Click **Apply** and **OK**.

## Ongoing maintenance

* The patched `compile_commands.json` is forked from the real commands. Anytime new files are added or removed you may need to regenerate the clone in the root of the workspace using the `root_compilation_db.py` script.
* You will likely want to edit your `.git/info/exclude` file to exclude the new `compile_commands.json` clone.