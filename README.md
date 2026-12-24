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
Multiface 3, for the +2A, +2B and +3. The Multiface 128 is the later board, with
the 87.2 ROM. The earlier 87.1 ROMs use different ports, so they won't work here.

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
They use a stand-in ROM whose bytes are the low byte of their address.

| Area | Checked against |
|---|---|
| Multiface 128 ports, paging, hiding, button and page-in read | "control circuit (kio).png", a [circuit traced from the board by Kio](https://k1.spdns.de/Vintage/Sinclair/82/Peripherals/). Romantic Robot's manual gives the same two `IN` ports, and says the interface starts off and the button turns it on |
| Multiface 3 ports, paging, hiding, button, all-RAM mode and paging copies | Kio's "more equations.txt" (2015) and "gal.asm", from the same site |
| ROM size check | The crate's own behaviour |

On 24 December 2026 I also ran Romantic Robot's own ROMs, two for each model, on
the 128K and +3. The menu opened, "o" switched the interface off, and "r"
returned to the Spectrum. The ROMs aren't mine to publish, so that isn't an
automatic test.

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

- **Each circuit was traced by one person.** I have no second trace, and no
  measurement from a real Multiface.
- **Bits the interface doesn't drive.** They read as 1 here. On a real Spectrum
  they would show whatever was left on the bus.

## Not modelled

- The Multiface One, and the earlier Multiface 128 with an 87.1 ROM.
- `/NMI` staying low until the software's `OUT`. The Z80 acts only on the falling
  edge, so the crate releases it at the NMI fetch.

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

Licensed under MIT or Apache-2.0, whichever you prefer. The repository's
`docs/provenance.md` says how we checked the code.
