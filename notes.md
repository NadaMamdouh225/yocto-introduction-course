# Assignment 01 Notes: Cross-Compiled C Application and Shared Library  

## 1. Toolchain Used

- **Target architecture:** AArch64 (64-bit ARM Linux).
- **Cross-compiler:** `aarch64-linux-gcc.br_real`
- **Toolchain version:** GCC 13.3.0
- **Toolchain distribution:** Buildroot 2021.11.
- **Cross-compiler prefix:** `aarch64-linux-`

## 2. Build Command

The project uses a Makefile to automate compilation and linking.

To perform a clean build:

```bash
make clean && make
```

The build generates two artifacts:

- `hello`: A dynamically linked AArch64 executable.
- `libmessage.so`: An AArch64 shared library containing the `print_message()` implementation.

The `CROSS_COMPILE` variable allows the toolchain prefix to be configured without modifying the Makefile.

## 3. Runtime Loader Choice

I used `$ORIGIN` as the runtime library search path.

The executable is linked with:

```makefile
-Wl,-rpath,'$$ORIGIN'
```

`$ORIGIN` is a dynamic-linker variable that resolves to the directory containing the executable.

This allows the dynamic loader to locate `libmessage.so` when both the executable and shared library are placed in the same directory.

This approach avoids hardcoding an absolute path from the development machine and makes the application easier to deploy on another compatible AArch64 Linux system.

The runtime search path was verified using:

```bash
aarch64-linux-readelf -d hello | grep -E 'RPATH|RUNPATH'
```

## 4. CI Workflow and QEMU Execution

A GitHub Actions workflow was configured to automate the cross-compilation and execution process.

The workflow performs the following steps:

1. **Checkout:** Retrieves the project source code from the repository.
2. **Install dependencies:** Installs the AArch64 cross-compilation toolchain, Binutils, and QEMU user-mode emulator.
3. **Build:** Executes `make clean` and `make` to generate the AArch64 executable and shared library.
4. **Architecture verification:** Uses `file` to verify that both generated artifacts target AArch64.

### Running the executable with QEMU

Since GitHub-hosted runners use x86-64 architecture, QEMU user-mode emulation is used to execute the AArch64 application without requiring physical ARM64 hardware.

The executable can be launched using:

```bash
qemu-aarch64 -L /usr/aarch64-linux-gnu/ ./hello
```

The expected output is:

```text
Hello from a shared library!
```

This verifies that the cross-compiled executable can run under ARM64 emulation and successfully load and call the shared library.