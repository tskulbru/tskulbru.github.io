---
layout: ../../layouts/post.astro
title: 'Two Bytes Between My 8BitDo Controller and My Apple TV'
pubDate: 2027-01-01
description: 'The 8BitDo Ultimate 2C Wireless works with Apple TV on a 1.06 beta firmware, but not on stock 1.09. I had Claude Code reverse engineer the official updater, find the change that mattered, and port it to 1.09. It came down to a two-byte Bluetooth product ID, and the tool is now open source.'
author: 'Torstein Skulbru'
excerpt: "8BitDo's 1.06 beta worked with Apple TV. Version 1.09 didn't. The difference that mattered was two bytes, and finding them took a disassembler, a firmware diff and a flasher written from scratch."
image:
  src: '/images/8bitdo-apple-tv-hero.webp'
  alt: 'A game controller connected to a TV by a dashed line, with the product ID bytes 1b 30 changing to 02 60 between them.'
tags: ['reverse-engineering', 'firmware', 'rust', 'claude-code', 'apple-tv', 'gaming', 'linux']
---

I stream games from a PC to my Apple TV with Sunshine and Moonlight, and I play with an 8BitDo Ultimate 2C Wireless. 8BitDo once put out a beta firmware, 1.06 beta 1, that makes that controller work with Apple TV over Bluetooth. The current firmware, 1.09, doesn't have that change.

So I could have Apple TV support or the newer firmware. I wanted both. The official updater is also a Windows program, and I don't have Windows.

I pointed Claude Code at the updater and asked it to work out how flashing works, show me the evidence, and build the same thing in Rust. The result is [8bitdont](https://github.com/tskulbru/8bitdont).

## How the updater talks to the controller

The updater turned out to be pleasantly boring. It doesn't use a custom driver or a special USB mode. It opens one of the controller's ordinary HID interfaces and sends 64-byte reports back and forth.

Once the disassembly was mapped out, a firmware update looked like this:

1. Ask the controller for its firmware ID, and stop if the file is for a different one.
2. For each 4 KB block, ask the controller for a checksum and compare it with the file.
3. If they differ, erase the block and write it again, 46 bytes at a time.
4. Check every block once more, then commit and reboot.

Step 2 is a nice design. Blocks that already match are skipped, so a small change is a small write. It also turned out to be the most useful part for testing, which I'll get back to.

I asked for evidence because a confident guess about a flash protocol is an expensive thing to be wrong about. Every command in the [protocol notes](https://github.com/tskulbru/8bitdont/blob/main/PROTOCOL.md) points to an address in the original program, so anyone can check it.

## Finding the Apple TV change

The next question was what 8BitDo had changed in the beta. We had the normal 1.06 and 1.06 beta 1, so we could compare them.

A plain byte comparison was no help. The beta is a full rebuild, and a bit of new code early on had pushed everything after it 112 bytes along, so nearly every address was different. The chip is a Telink part with its own instruction set, so both images went through Telink's disassembler. With the shifted addresses accounted for, only a few differences were left:

- some smoothing of the stick's centre position, which 1.09 already has
- the beta number, in a couple of places
- the version and the checksum
- one changed Bluetooth ID

The last one is the interesting one:

```text
1.06         02 c8 2d 1b 30 01 00
1.06 beta 1  02 c8 2d 02 60 01 00
```

This is the record a Bluetooth device uses to say who made it and what it is. `c8 2d` is 8BitDo. The next two bytes are the product ID, stored backwards, and they go from `0x301b` to `0x6002`.

That's the Apple TV support. The controller already sent its buttons and sticks correctly. It just introduced itself as something Apple didn't recognise. According to [another project](https://github.com/vomba/8bitdo-ultimate-2c-apple) that dug into the Apple side, `0x6002` is the ID of 8BitDo's SN30 Pro+, which Apple has a controller profile for.

## Porting it to 1.09

After all that, the patch is almost silly. Find the same record in 1.09, change two bytes, and recalculate the four-byte checksum at the end of the image. Six bytes in a 75 KB file.

The checksum has one quirk: it's a standard CRC-32 without the final inversion. We could be sure of that because the same calculation gave the right answer for all three of 8BitDo's own files.

## Testing it without erasing anything

Then I got a new controller, still on stock 1.09, and wanted the patch on that one.

The flasher had a dry run, and the dry run passed. But it only asked for the ID and the version. It never touched the block checksums, and those decide what gets erased. If we'd misread that one reply, the tool would have started wiping blocks that were fine.

So before flashing we added a `diff` command that asks for every checksum and writes nothing. Against the stock file:

```text
0 of 19 blocks differ
```

And against the patched one:

```text
block 0x11000: device 0xd7c6 file 0x9b50
block 0x12000: device 0x8146 file 0x0939
2 of 19 blocks differ
```

That's exactly what should happen: one block holds the product ID and the other holds the checksum. It showed that we were reading the controller correctly, and that the flash would touch those two blocks and nothing else.

Then I flashed it, paired it with the Apple TV, and it worked.

If you're writing a tool that can break hardware, build the read-only version of the dangerous step first. Ours was about 25 lines.

## Someone else found the same two bytes

While preparing the repo I looked around for similar projects, and found that [vomba/8bitdo-ultimate-2c-apple](https://github.com/vomba/8bitdo-ultimate-2c-apple) had already published the same fix. They worked from the other end, by looking at which controller profiles Apple ships and trying IDs until one fit. They list a SHA-256 for their patched file, so I compared it with mine.

They're identical, down to the last byte. I can't think of a better review than that.

Their project runs on a Mac, backs up the controller first and covers recovery mode. Mine runs on Linux. If you want an Xbox identity and rumble on macOS, look at [Alan-Gomes/8bitdo-macos](https://github.com/Alan-Gomes/8bitdo-macos).

## Try it yourself

The [README](https://github.com/tskulbru/8bitdont) has the full steps, including where to get the stock firmware and the checksums to compare against. 8BitDo's firmware isn't in the repo, since it isn't mine to share. You download it from them and patch it locally.

Some things to know first:

- **It's only for the Ultimate 2C Wireless.** 8BitDo has several controllers with very similar names, and this isn't for the others.
- **It's unofficial, and flashing can brick a controller.** It worked on mine. I can't promise it will on yours.
- **I've only tested it on Linux.**
- **An official update will probably remove the patch**, and you'd have to apply it again.

And 8BitDo, if you're reading: it's two bytes. You already wrote them once.
