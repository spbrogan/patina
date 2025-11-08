# Introduction

**Welcome to Patina** - a pure Rust project dedicated to evolving and modernizing UEFI system firmware with a strong focus on security, performance, and reliability. This book serves as high-level documentation for developers wanting to contribute and platform owners looking to leverage Patina for their next project.

Patina is has a number of distinct parts and functionality.

* __Patina Core__ is a system firmware core (functionality for memory management, paging, interrupts, debugger, dispatching, logging, state and config management, etc) written in Rust with an extensibility interface for adding [Patina components](component/getting_started.md).  This core provides some basic services and as Patina scales to more  environments common elements will be promoted to the core.  

* __Patina Components__ are platform configured plug-ins with functionality that may change system hardware or software state and/or may produce [Patina services](services/getting_started.md). The Patina project has an expanding list of components but components also are expected to come from outside the Patina project.

* __Patina Services__ provide a way to share functionality with other components to use and allow for a system with greater capability than that which is only defined by the core.

* __Patina Dxe Core__ is a instantiation of the Patina Core to fulfill the responsibilities of the DXE core and the DXE phase in a traditional [UEFI spec](https://uefi.org/specifications) defined boot process.  At the moment, this is where the greatest amount of active work is ongoing.  


```mermaid
flowchart TD

 subgraph Components["Components"]
    direction TB
        plugin2["Component1"]
        plugin2 -- produces -->Service2["Service1"]
        pluginN["Component2"] -- uses --> Service2
        pluginN -- produces -->ServiceN["Service2"]
        plugin3["Component3"]
  end
  subgraph ffs["Flash File System EFI Images"]
    direction TB
        ffs2["UEFI Driver"]
        ffs2 -- produces -->protocol2["UEFI protocol"]
        ffsN["Edk2 Driver 2"] -- uses --> protocol2
        ffsN -- produces -->protocolN["UEFI protocol2"]
  end
    consumer_bin["Platform Patina DXE Core"] -- uses --> patina_core["patina_dxe_core"]
    consumer_bin -. optionally uses .-> plugin_crates["Other Crates"]
    patina_core -- uses --> internal_crates
    patina_core -. depends on .-> patina_sdk["patina (SDK crate)"]
    patina_core -- dispatches --> Components
    patina_core -- dispatches --> ffs
    plugin2 -. depends on .-> patina_sdk
    plugin3 -. depends on .-> patina_sdk
    pluginN -. depends on .-> patina_sdk

    patina_core:::patina
    internal_crates:::patina
    patina_sdk:::patina
    plugin3:::patina

    classDef patina fill:#8255,stroke-dasharray: 5 5

```
---
Above is a high level view of __what__ Patina is and the combination of parts.  Below describes __where__ and __how__ Patina is used as part of your platform's UEFI firmware.  In short, you just have to swap out a couple of components and ensure you meet the [Patina Requirements](integrate/patina_dxe_core_requirements.md).  

``` mermaid

block-beta
  columns 1
  Title["Traditional UEFI Boot Flow"]
  block:ID
    reset["SOC Reset"]
    sv_init["SV Init code \n (SEC + PEI) \nor (Pre-Uefi/PayloadPkg) \nor (Coreboot)"]
    block:dx
      columns 1
      Dxe["Dxe Phase"]
      block:d2
        core["Edk2 Dxe Core"]
        D["Dxe Drivers"]
        U["UEFI Device Drivers"]
      end
    end
    Bds["Boot Device Selection Phase"]
    OS["Operating system loader"]
  end
  style Title fill:#969;
  TitleN["UEFI Boot Flow with Patina"]
  block:ID2
    reset2["SOC Reset"]
    sv_init2["SV Init code \n (SEC + PEI) \nor (Pre-Uefi/PayloadPkg) \nor (Coreboot)"]
    block:dx2
      columns 1
      Dxe2["Dxe Phase"]
      block:abcd
        core3["Patina Dxe Core"]
        pc["Patina Components"]
        Dd["Dxe Drivers"]
        U3["UEFI Device Drivers"]
      end
    end
    Bds2["Boot Device Selection Phase"]
    OS2["Operating system loader"]
  end

  style TitleN fill:#169;
  style core3 fill:#f82;
  style pc fill:#f82;

```



**This book is the "catch-all" for Patina:** it contains various documentation regarding Patina that can be broken up
into these 5 categories:

1. Background of Patina and its goals.
2. Integrating the Patina code into your platform.
3. Developing Patina components.
4. Contributing to Patina.
5. Development guidance and standards that apply to both Patina and Patina component developers.

If you have not read this book before, we suggest you start with **(1) [Patina Background](patina.md)**, which outlines
the project's goals and design philosophy. You can also watch an overview of
[Patina presented at UEFI Plugfest 2025](#patina-overview-at-uefi-plugfest-2025).

## Patina In Action

If you want to see Patina being actively used and "in action", then check out these two repositories:

**1. [patina-qemu](https://github.com/OpenDevicePartnership/patina-qemu/):** This repository has two virtual
  platforms, both of which use the patina-dxe-core. You can find setup instructions for building and running them
  locally in that repository's readme.

**2. [patina-dxe-core-qemu](https://github.com/OpenDevicePartnership/patina-dxe-core-qemu):** This repository contains
  the patina-dxe-core binary crates used by the two virtual platforms in `patina-qemu`. If you'd like to experiment,
  you can clone this repo, modify the DXE core, and use the override feature in `patina-qemu` to boot with your
  customized build.

## Important Crates and Repositories

The Patina project maintains a large list of distinct crates throughout our various repositories
(See [below](#all-repositories)) in order to support proper decoupling and faster build times. If you are just starting
with Patina, there are two main crates that you should review:

**1. [patina_dxe_core](https://crates.io/crates/patina_dxe_core):** The library crate containing the [Patina DXE Core](https://docs.rs/patina_dxe_core/latest/patina_dxe_core/struct.Core.html)
struct definition. This struct is instantiated and configured by a platform in their own respective binary crate,
which ultimately compiles to an EFI binary.

**2. [patina](https://crates.io/crates/patina):** The SDK for working with Patina, whether you are creating a Patina
component or developing the Patina DXE core.

## Putting it all together

The [patina-dxe-core](https://crates.io/crates/patina_dxe_core) crate provides the UEFI spec compliant Patina DXE Core.
The Core produces the [EFI System Table](https://uefi.org/specs/UEFI/2.10/04_EFI_System_Table.html) (with the core
provided services) and a PI spec compliant* [DXE Dispatcher](https://uefi.org/specs/PI/1.8/V2_DXE_Dispatcher.html).

Outside of UEFI spec compliance, platforms can attach Patina Components, which are conceptually similar to UEFI
components, but are pure Rust and monolithically compiled with the Patina DXE Core. Some components are written and
maintained by Patina, but are still optional. Over time, the Patina project will add more generically useful
components. We are expecting that additional components will be written by platform maintainers. These may be specific
to their platform or generic for the Patina ecosystem. See [Patina Component Model](component/getting_started.md)
for more information.

```mermaid
flowchart TD
 subgraph internal_crates["Internal Crates (1..N)"]
    direction TB
        internal2["Crate"]
        internalN["Crate"]
  end
 subgraph plugin_crates["Component Crates (1..N)"]
    direction TB
        plugin2["Component"]
        pluginN["Component"]
  end
    consumer_bin["Platform Patina DXE Core (binary)"] -- uses --> patina_core["patina_dxe_core"]
    consumer_bin -. optionally uses .-> plugin_crates
    patina_core -- uses --> internal_crates
    patina_core -. depends on .-> patina_sdk["patina (SDK crate)"]
    plugin2 -. depends on .-> patina_sdk
    pluginN -. depends on .-> patina_sdk
    internal2 -. depends on .-> patina_sdk
    internalN -. depends on .-> patina_sdk
```

## All Repositories

<!-- markdownlint-disable MD013 -->
| Repository | Description |
|------------|-------------|
| [patina](https://github.com/OpenDevicePartnership/patina) | Core codebase for Patina containing Patina-only crates. |
| [patina-readiness-tool](https://github.com/OpenDevicePartnership/patina-readiness-tool) | A DXE core replacement binary that reviews HOBs passed from PEI to DXE to validate your platform is ready to use the Patina DXE Core. |
| [patina-fw-patcher](https://github.com/OpenDevicePartnership/patina-fw-patcher) | A developer tool to quickly patch a new patina-dxe-core binary into a platform's firmware |
| [patina-paging](https://github.com/OpenDevicePartnership/patina-paging) | A paging solution we believe is generic enough to be useful outside of Patina. |
| [patina-mtrr](https://github.com/OpenDevicePartnership/patina-mtrr) | A x86_64 MTRR solution we believe is generic enough to be useful outside of Patina. |
| [patina-edk2](https://github.com/OpenDevicePartnership/patina-edk2) | A collection of definitions and helper utilities designed for EDK II-style C firmware projects that integrate Patina. |
| [patina-dxe-core-qemu](https://github.com/OpenDevicePartnership/patina-dxe-core-qemu) | A reference implementation of patina-dxe-core for our two virtual QEMU platforms. |
| [patina-qemu](https://github.com/OpenDevicePartnership/patina-qemu/) | Two reference virtual platforms (Q35, SBSA) |
| [patina-devops](https://github.com/OpenDevicePartnership/patina-devops) | A repository containing github workflows, actions, and notebooks used across our repositories. |
<!-- markdownlint-enable MD013 -->

## Final Notes

```admonish info
This documentation aims to be as detailed as possible, not assuming any previous knowledge. However some general Rust
knowledge is beneficial throughout the book, and some EDK II knowledge is beneficial to understanding how consume the
final pure-Rust platform Patina DXE core in EDK II style firmware.
```

While you can navigate to any section in this book via the left-side navigation bar, here are the quick links to the
start of the different sections mentioned above:

1. [Patina Background](patina.md)
2. [Platform Integration](integrate/patina_dxe_core_requirements.md)
3. [Component Development](component/getting_started.md)
4. [Contributing to Patina](todo!())
5. [Developer Guides](dev/documenting.md)

## Patina Overview at UEFI Plugfest 2025

<div style="text-align: center; margin: 20px 0;">
  <iframe width="853" height="480"
    src="https://www.youtube.com/embed/iKzHrhpCgUI"
    title="YouTube: Patina at UEFI Plugfest 2025"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
    allowfullscreen>
  </iframe>
</div>
