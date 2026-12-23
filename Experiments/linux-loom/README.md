# Loom rendering experiments

I kept the source tree at `7dbdc74c`, the version used by my [Ubuntu port](https://github.com/MakStashkevich/telegram-macos/tree/archive/linux-loom/LinuxPort). The Linux prototype reused Loom documents and the desktop runtime. It still used a separate window host. I could run parts of the navigation logic, but the original navigation stage and chat controllers still needed AppKit.

The patches here cover separate macOS performance experiments. Metal measurements do not measure Linux performance. These patches target different revisions and should not be stacked.

## Work that landed

| Change | Upstream | Local patch and base |
| --- | --- | --- |
| Metal layer lifetime regression test | [#601](https://github.com/TelegramMessenger/Loom/pull/601) | [layer-release](variants/layer-release.patch) on `0514926d` |
| Reuse unchanged lines in streaming text | [#603](https://github.com/TelegramMessenger/Loom/pull/603) | [streaming](variants/streaming.patch) on `eb814d2e` |
| Skip redundant contents gravity checks | [#640](https://github.com/TelegramMessenger/Loom/pull/640) | [mirror](variants/mirror.patch) on `cc253129` |
| Smaller scratch pages for medium groups | [#807](https://github.com/TelegramMessenger/Loom/pull/807) | [medium-pages](variants/medium-pages.patch) on `e55f8e74` |
| Reproducible animated benchmark snapshots | [#918](https://github.com/TelegramMessenger/Loom/pull/918) | [snapshots](variants/snapshots.patch) on `a938272f` |

## Experiments I left open

I tried smaller scratch pages, smaller Metal atlases, batching page submissions and limiting the command queue. In the first local 34-scene run on an Apple M4, 33 scenes had lower peak memory and the median reduction was 10.66%. That result covered the combined pinned experiment. It does not isolate the effect of queue depth or predict results on current upstream. I did not finish validating every visual difference or establish a consistent energy improvement. The GPU backend has since changed how offscreen passes share work.

| Loom patch | Loom base | Companion GPUI patch and base |
| --- | --- | --- |
| [metal-pages](metal-pages.patch) | `7dbdc74c` | [gpui-metal](gpui-metal.patch) on `f70e01d8` |
| [snapshot-replay](snapshot-replay.patch) | `7dbdc74c` | Earlier replay experiment, independent of Metal |
| [scratch-pages](scratch-pages.patch) | `c92403a6` | Earlier page sizing experiment |
| [combined](combined.patch) | `c3d2fb81` | [candidate](variants/candidate.patch) on `a2fe3301` |
| [batch](batch.patch) | `a938272f` | [gpui-queue](gpui-queue.patch) on `a2fe3301` |

The [variants](variants/) directory also contains standalone page and adaptive experiments for Loom `c92403a6`, port and queue experiments for GPUI `f70e01d8`, and a separate GPUI main patch for `a923622d`. The batch experiment references a local GPUI commit. To build it you would need to point Cargo at a matching patched GPUI checkout. I did not publish that dependency as a third fork.

To check the pinned Loom patches individually from this branch, run

```sh
git apply --check Experiments/linux-loom/metal-pages.patch
git apply --check Experiments/linux-loom/snapshot-replay.patch
```

These commands check patch context only. For the other variants use a disposable checkout of the matching base. I have not rerun the performance suite after archiving.
