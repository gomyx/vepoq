# vepoq

Kernel module dependency explainer tool: vepoq shows why a Linux driver is loaded, what holds it and whether it can be removed.

## Module in use

Trying to unload a module often ends with a one line refusal and no hint of who is responsible. The information is spread across `lsmod`, sysfs, udev and the boot configuration. vepoq gathers it into one view.

## Usage

```sh
vepoq btusb
vepoq --remove-plan nvidia
vepoq --why-loaded pcspkr
```

Nothing is loaded or unloaded by any of these.

## Holders

Dependent modules are listed recursively, then open file descriptors on device nodes, mounted filesystems and network interfaces bound to the driver. The reference count from the kernel is compared with what was found, and an unexplained remainder is stated openly.

## Why it was loaded

A module arrives because hardware matched an alias, because a configuration file listed it, because another module required it or because someone ran a command. vepoq checks each and reports the evidence, including the matching modalias string for hardware.

## Removal plan

The plan is an ordered list of commands: stop these services, unmount this, remove these modules in this order. It is printed for you to run, and steps that would cut the network or the root filesystem are marked in red.

## Keeping it out

A blacklist entry stops automatic loading by alias but does not stop another module from pulling the driver in. The report shows which form is needed and whether the initramfs must be rebuilt for it to apply during early boot. Forgetting that second step is why a blacklisted driver keeps coming back.

## Parameters

Current parameter values are read from sysfs and shown with their descriptions, marking those that differ from the default and naming the file that set them.

## Signatures and taint

Unsigned or out of tree modules taint the kernel, and the report explains the flag letters in words. Under secure boot an unsigned module will not load at all.

## Permissions

Most information is readable by any user. Open device handles belonging to other users need root, and the output says when that section is incomplete.

## Exit status

0 if removable now, 1 if something holds it, 2 if no such module exists.

## Built in drivers

Some drivers are compiled into the kernel and have no module to remove. The tool says so and lists the boot parameter that disables one where such a parameter exists.

## Requirements

It needs a mounted sysfs and the standard kmod utilities, and it runs on any modern distribution.

## Comparing boots

`--snapshot` records the loaded modules with their reasons, and comparing two snapshots shows what a kernel upgrade or a new device changed. This is quicker than reading two boot logs side by side.

## Container hosts

Modules are shared by the host and every container, so a container cannot load its own. When run inside one, the tool explains that and shows what the host has loaded as far as it can see.

## Installing

It is a single script, safe to copy to a rescue system.

## Firmware

A driver can load successfully and still fail because its firmware file is missing from disk. The report lists the firmware each module asks for and marks the ones that cannot be found, along with the kernel log line if one is readable.
