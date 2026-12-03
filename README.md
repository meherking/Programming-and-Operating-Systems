# Programming-and-Operating-Systems
# Operating Systems Labs

Lab work for **[Programming and Operating Systems]** at Softwarica College of IT & E-Commerce (in collaboration with Coventry University).

**Student:** Meher Shilpakar | **Student ID:** 250611 | **Coventry ID:** 17107064
**Programme:** BSc (Hons) Ethical Hacking and Cybersecurity
**Instructor:** [Rupak Rajbanshi]

## Contents

Each folder holds the C source for one lab and its written report (with terminal screenshots).

| Folder | Topic | Programs | Key tools |
|---|---|---|---|
| `lab-process-lifecycles/` | Process lifecycles, PID/PPID, exit codes, standard I/O | `task1_alive.c` `task2_identity.c` `task3_exit.c` `task4_input.c` `task5_control.c` | `ps`, `echo $?` |
| `lab-elf-linking/` | C libraries, static vs dynamic linking, ELF structure | `procinfo.c` | `readelf`, `ldd` |
| `lab-data-types-memory/` | Data type sizes and memory segment addresses | `datatypes.c` `memory_map.c` `pointer_heap.c` | `sizeof`, `%p` |
| `lab-3.1-text-data-segments/` | `.text`, `.rodata`, `.data` and byte order | `demo2.c` | `gdb`, `info files`, `x` |
| `lab-3.2-runtime-topography/` | `.bss`, heap and stack mapping | `demo.c` | `gdb`, `info proc mappings`, `readelf -l` |

Reports are the `.docx` / `.pdf` files inside each folder.

## Environment

- Ubuntu container (Docker) on macOS, architecture `aarch64`
- `gcc` (build-essential), `gdb`, `binutils`

```bash
docker run -it --name oslab --cap-add=SYS_PTRACE --security-opt seccomp=unconfined \
  -v "$(pwd)":/work -w /work ubuntu bash
apt update && apt install -y build-essential gdb procps
```

## Build and run

```bash
gcc file.c -o file && ./file          # normal programs
gcc -g demo.c -o demo && gdb -q ./demo   # gdb labs (3.1 and 3.2), compiled with -g
```

Static build for the linking lab: `gcc -static procinfo.c -o procinfo_static`

## Notes

- Addresses differ between machines and runs (PIE and ASLR). Inside gdb, ASLR is off, so addresses are stable there.
- Compiled binaries are not committed, only source and reports.
