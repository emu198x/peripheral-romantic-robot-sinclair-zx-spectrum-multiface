# peripheral-romantic-robot-sinclair-zx-spectrum-multiface

Romantic Robot's Multiface 128 and Multiface 3 for the ZX Spectrum, as a Rust
crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-peripheral-romantic-robot-sinclair-zx-spectrum-multiface`](https://github.com/emu198x/peripheral-romantic-robot-sinclair-zx-spectrum-multiface/tree/main/crates/emu198x-peripheral-romantic-robot-sinclair-zx-spectrum-multiface) | [crates.io](https://crates.io/crates/emu198x-peripheral-romantic-robot-sinclair-zx-spectrum-multiface) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Spectrum machines that accept one use it.

## What it models

A Multiface holds 8 KB of ROM and 8 KB of RAM. Pressing its red button pulls
the Z80's `/NMI` line. When the CPU then fetches the NMI vector at `$0066`,
the interface pages itself in over the bottom 16 KB: ROM at
`$0000-$1FFF` and RAM at `$2000-$3FFF`. The crate models:

- **Paging:** the button, the `/NMI` line and the page-in on the `$0066`
  fetch. Memory is overlaid through `MemoryIntercept`.
- **Ports:** both models answer a partially decoded port, mask `$0072`,
  value `$0032`. A7 chooses the action. On the Multiface 128 a read with A7
  high pages in and one with A7 low pages out. The Multiface 3 is the other
  way round.
- **Paging copies:** the Multiface 128 answers its page-in read with `$FF` or
  `$7F`, from bit 3 of the last `$7FFD` write. The Multiface 3 keeps its own
  copy of the last write to `$1FFD`, `$3FFD`, `$5FFD` and `$7FFD`, and answers
  with the low nibble of the one A13 and A14 choose.
- **Button arming:** any `OUT` to the port re-arms the red button, which a
  press disables until then.
- **Stealth:** an `OUT` while paged in sets whether a later `IN` may page it in
  again. A7 high enables it and A7 low hides it. After a reset it starts hidden.

The ROM is Romantic Robot's firmware. It comes from the user and is never part
of this crate. The crate implements the `Peripheral` trait and its
`MemoryIntercept` from
[`emu198x-bus-sinclair-zx-spectrum`](https://crates.io/crates/emu198x-bus-sinclair-zx-spectrum).
A machine that owns one calls its hooks from its own bus handler. The crate
depends on no machine.

It covers two models: the Multiface 128, for the 48K, 128K and grey +2, and the
Multiface 3, for the +2A, +2B and +3. The source does not distinguish hardware
revisions within a model, and I have not checked whether any behaves
differently.

## Using it

```rust
use emu198x_bus_sinclair_zx_spectrum::{MemoryIntercept, Peripheral};
use emu198x_peripheral_romantic_robot_sinclair_zx_spectrum_multiface::{
    Multiface, MultifaceModel, MULTIFACE_MEMORY_BYTES,
};

let mut multiface = Multiface::new(MultifaceModel::M128);
let rom = vec![0u8; MULTIFACE_MEMORY_BYTES]; // the user's own 8 KB image
multiface.attach(MultifaceModel::M128, &rom).expect("an 8 KB ROM attaches");

assert!(multiface.press_button());
multiface.on_m1(0x0066); // the CPU fetches the NMI vector
assert!(multiface.is_paged());
assert_eq!(multiface.read_memory(0x0066), Some(0));
```

The [API documentation](https://docs.rs/emu198x-peripheral-romantic-robot-sinclair-zx-spectrum-multiface)
is on docs.rs.

## How it is checked

The tests are unit tests in
[`src/lib.rs`](https://github.com/emu198x/peripheral-romantic-robot-sinclair-zx-spectrum-multiface/blob/main/crates/emu198x-peripheral-romantic-robot-sinclair-zx-spectrum-multiface/src/lib.rs).
They use a stand-in ROM whose bytes are the low byte of their address, and
they name no outside source. The source's header comment records where the
rules came from: the port decoding, the paging and the stealth rules follow
Fuse's `peripherals/multiface.c`, which cites the Multiface 128 user guide
for `IN A,($BF)` and `IN A,($3F)` and x128.speccy.cz for the Multiface 3's
reversed sense.

| Area | Checked against |
|---|---|
| Port decoding, paging and stealth | Rules taken from Fuse; the tests assert them and name no other source |
| Multiface 128 page-in read and `$7FFD` copy | The crate's own behaviour; no outside source named |
| Multiface 3 paging copies | The crate's own behaviour; no outside source named |
| Button arming and `/NMI` | The crate's own behaviour; no outside source named |
| ROM size check, reset | The crate's own behaviour; no outside source named |

No test here compares the crate with a real Multiface.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Aromantic-robot-sinclair-zx-spectrum-multiface),
where this crate's issues carry the
`chip:romantic-robot-sinclair-zx-spectrum-multiface` label. This list was last
checked against it on 10 December 2026.

No accuracy bugs are open against this crate.

## Uncertainties

These are places where I don't know that the crate is right.

- **The rules come from an emulator, not from hardware.** The port decoding,
  paging and stealth behaviour follow Fuse. Fuse in turn cites the Multiface
  128 user guide and a web page for the Multiface 3. I have no measurement from
  a real Multiface to check any of it.

## Not modelled

Nothing is recorded as deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Spectrum model and the Multiface model,
include the program or port sequence, and say what real hardware does and how
you know: a manual page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/peripheral-romantic-robot-sinclair-zx-spectrum-multiface/blob/main/crates/emu198x-peripheral-romantic-robot-sinclair-zx-spectrum-multiface/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
