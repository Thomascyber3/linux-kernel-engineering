
# Linux Kernel Engineering & Operating System Modification

**Author:** Thomas R. Taylor Jr.  
**Institution:** University of Maryland Global Campus (UMGC)  
**Course:** CYOP 635 — Computing and Mathematics for Cyber Operations  
**Completed:** November 24, 2026  
**Environment:** UMGC MARS Virtual Learning Environment — Ubuntu Azure Linux

## Project Overview

This project involved modifying, compiling, packaging, installing, and verifying a customized Ubuntu Linux kernel in an authorized academic virtual machine.

The primary objective was to demonstrate practical operating system engineering by integrating a custom Linux system call and successfully booting the modified kernel.

## Cybersecurity Skills Demonstrated

- Linux system administration
- Operating system internals
- Linux kernel source code modification
- System call development and registration
- Kernel compilation and packaging
- Debian package management
- Software dependency management
- GRUB bootloader configuration
- Kernel installation and verification
- Linux command-line troubleshooting
- Software testing and code coverage analysis

## Tools and Technologies

| Tool | Application |
|---|---|
| Ubuntu Linux | Operating system environment |
| Azure Linux kernel | Kernel development platform |
| C | Kernel source code modification |
| Bash | Linux command-line operations |
| APT | Repository and dependency management |
| fakeroot | Simulated root permissions for packaging |
| LLVM | Kernel development toolchain |
| dwarves | Kernel development support |
| GNU Make | Kernel build automation |
| dpkg | Debian package installation and verification |
| GRUB | Bootloader configuration |
| Nano | Source code editing |
| grep | Source code modification verification |

## Phase 1 — Kernel Environment Preparation

I identified the initially running Ubuntu Azure kernel using:

    uname -r

The documented initial kernel version was:

    6.11.0-1018-azure

I enabled the required Ubuntu source repository, updated package repositories, and installed the development dependencies required for kernel compilation.

The downloaded kernel source directory was:

    linux-azure-6.11-6.11.0

I verified the presence of the kernel Makefile and required Debian packaging directories.

## Phase 2 — Custom System Call Development

I added a custom system call named jarcall to the Linux kernel source.

### System Call Implementation

The custom implementation was added to kernel/fork.c:

    SYSCALL_DEFINE0(jarcall)
    {
        pr_info("Hello from JAR sys call");
        return 0;
    }

The function is designed to write a message to the kernel log and return a successful status when invoked.

### System Call Declaration

The corresponding declaration was added to:

    include/linux/syscalls.h

    asmlinkage long sys_jarcall(void);

### System Call Registration

The custom system call was registered in:

    arch/x86/entry/syscalls/syscall_64.tbl

Using the following laboratory-specific entry:

    548 common jarcall sys_jarcall

### Modification Summary

| Modified File | Purpose |
|---|---|
| kernel/fork.c | Implemented custom system call |
| include/linux/syscalls.h | Declared system call |
| arch/x86/entry/syscalls/syscall_64.tbl | Registered system call number |

All three modifications were verified using Linux command-line search utilities before compilation.

## Phase 3 — Kernel Compilation

I prepared the modified kernel source and verified that the required build dependencies were available.

The kernel packaging process used:

    fakeroot debian/rules clean

    fakeroot debian/rules binary

The documented kernel build completed successfully with an exit status of zero.

## Phase 4 — Debian Package Generation

The kernel compilation process generated 11 Debian package files.

The generated packages included:

- Modified Linux kernel image
- Kernel headers
- Kernel modules
- Additional kernel modules
- Kernel build information
- Supporting Linux tools packages

The generated files were examined to verify successful package creation.

## Phase 5 — Kernel Installation and Boot Configuration

I installed the required modified kernel packages and verified their installation using Debian package-management utilities.

Additional verification included:

- Presence of the modified kernel image
- Initial RAM filesystem
- Kernel configuration file
- System map
- GRUB bootloader recognition
- Boot-selection configuration

I configured a one-time kernel boot selection and restarted the virtual machine.

## Phase 6 — Runtime Verification

Following the reboot, I successfully reconnected to the Ubuntu virtual machine.

The running kernel was verified using:

    uname -r

The command returned:

    6.11.0-697-azure

This confirmed that the modified kernel had successfully installed and loaded.

## Documented Results

| Verification Activity | Result |
|---|---|
| Initial kernel identification | 6.11.0-1018-azure |
| Custom system call | jarcall |
| System call registration number | 548 |
| Source code modifications verified | 3 |
| Kernel compilation exit status | 0 |
| Debian packages generated | 11 |
| Modified kernel installed | Successful |
| Virtual machine reboot | Successful |
| Verified running kernel | 6.11.0-697-azure |

## Software Security and Code Coverage

As part of this project, I researched the importance of code coverage in Linux kernel development.

The analysis included:

- GCOV code coverage
- KCOV kernel execution coverage
- Identification of untested code paths
- Functional testing
- Kernel reliability and security
- Potential use of fuzz testing

Code coverage and functional testing are important because weaknesses in kernel-level software can affect operating system stability, memory management, and security.

## Findings and Limitations

- The custom system call implementation, declaration, and registration were verified in the source code.
- The modified kernel successfully compiled and generated Debian packages.
- The modified kernel successfully installed and booted.
- Successful kernel boot verification does not independently establish that the custom system call was invoked successfully.
- Future-time executable scheduling was examined as a proposed design rather than implemented functionality.
- GCOV and KCOV were researched but were not executed as documented laboratory tests.
- Additional functional testing and security validation would be required before production deployment.

## Professional Applications

This project demonstrates technical skills relevant to:

- Linux Systems Administrator
- Cybersecurity Analyst
- Security Engineer
- Systems Engineer
- Cloud Security Engineer
- DevSecOps Analyst
- Infrastructure Security Analyst

## Conclusion

This laboratory demonstrated my ability to examine operating system internals, modify Linux kernel source code, manage compilation dependencies, generate installation packages, and verify successful deployment of a customized operating system kernel.

The project strengthened my understanding of systems engineering, low-level software development, Linux infrastructure, and operating system security.

## References

- [Ubuntu Kernel Documentation](https://ubuntu.com/kernel)
- [Linux Kernel — Adding a New System Call](https://docs.kernel.org/process/adding-syscalls.html)
- [Linux Kernel — KCOV](https://docs.kernel.org/dev-tools/kcov.html)
- [Linux Kernel Testing Guide](https://docs.kernel.org/dev-tools/testing-overview.html)
- [Debian — fakeroot](https://manpages.debian.org/stable/fakeroot/fakeroot.1.en.html)

## Professional Portfolio

[View my cybersecurity portfolio website](https://thomascyber3.github.io)



## Supporting Laboratory Evidence

The following original screenshots document the Linux kernel modification, compilation, installation, and runtime verification process.

### 1. Original Linux Kernel Version

Identified the initially running Ubuntu Azure Linux kernel version 6.11.0-1018-azure.

![Original Linux Kernel Version](kernel-original-version.png)

### 2. Kernel Development Dependencies

Verified the installation of required development packages, including fakeroot, LLVM, libncurses-dev, and dwarves.

![Kernel Build Dependencies](kernel-build-dependencies.png)

### 3. Custom System Call Modification

Verified the implementation, declaration, and registration of the custom jarcall system call within the Linux kernel source.

![Custom System Call Modification](kernel-syscall-modification.png)

### 4. Kernel Build Exit Status

The laboratory report documented a successful kernel build with an exit status of zero.

![Kernel Build Exit Status](kernel-build-exit-status.png)

### 5. Generated Debian Packages

Verified the generation of 11 Debian packages associated with the modified Ubuntu Azure Linux kernel.

![Generated Debian Packages](kernel-generated-packages.png)

### 6. Modified Kernel Package Installation

Verified the installation and configuration of the required modified kernel packages using Debian package-management utilities.

![Installed Kernel Packages](kernel-installed-packages.png)

### 7. Kernel Boot File Verification

Confirmed the presence of the modified kernel image, initial RAM filesystem, configuration file, and system map.

![Kernel Boot Files](kernel-boot-files.png)

### 8. GRUB Boot Selection

Verified the one-time GRUB boot selection for the modified Linux kernel.

![GRUB Boot Selection](kernel-grub-boot-selection.png)

### 9. Successful Modified Kernel Runtime Verification

Following the system reboot, the uname -r command confirmed that the virtual machine was running the modified kernel version 6.11.0-697-azure.

![Modified Kernel Runtime Verification](kernel-modified-version.png)

---

These original laboratory screenshots demonstrate successful kernel modification, compilation, package generation, installation, and boot verification. Additional functional testing would be required to verify execution of the custom system call.

---

This project was completed within an authorized academic laboratory for educational and defensive cybersecurity purposes.
