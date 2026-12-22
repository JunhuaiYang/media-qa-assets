# Media QA Assets

A versioned test corpus for photo, video, RAW decoding and media-processing QA.
Media in `samples/` is stored in Git LFS. `catalog.json` records provenance,
file size, SHA-256, licence and distribution for each fixture.

## Layout

- `samples/community-cc0/` — cross-brand RAW compatibility fixtures with CC0 provenance.
- `samples/community-rawsamples/` — RAW-Samples.ch files with source-specific Creative Commons provenance.
- `samples/community-unlicensed/` — publicly sourced RAW files with no established redistribution licence.
- `samples/official/` — vendor RAW and SDK fixtures; upstream notices where supplied.
- `samples/camera/` — real camera photo and video fixtures contributed by the maintainer.
- `samples/synthetic/` — generated charts, video clips and LUTs for reproducible tests.
- `external/` — locally obtained third-party samples whose distribution is restricted;
  these are catalogued, but excluded from Git.
- `private/` — ignored local originals with no public release authorization.

Consumers should pin the Git revision and catalog SHA-256, then verify each
present sample against its catalog entry. To fetch the publicly hosted files:

```bash
git lfs install
git clone https://github.com/JunhuaiYang/media-qa-assets.git
cd media-qa-assets
git lfs pull
```

## Licensing

Licences are recorded per sample. The CC0 community files retain their source
and licence information; official samples retain upstream licence notices.
Generated and maintainer-contributed samples are available for media QA and testing.
The catalog also records RAW-Samples.ch files with current CC BY-SA and historical CC BY-NC-SA provenance, and samples
whose sources have not established a redistribution licence. Original rights
and source-specific terms apply to these files. No additional licence is
asserted by this repository.

## Provenance and regeneration

`samples/synthetic/tiny-h264-aac.mp4` is generated entirely from FFmpeg's
`testsrc2` and `sine` sources:

```bash
ffmpeg -hide_banner -loglevel error -y \
  -f lavfi -i "testsrc2=size=320x180:rate=30" \
  -f lavfi -i "sine=frequency=880:sample_rate=48000" \
  -t 1.2 -map 0:v:0 -map 1:a:0 \
  -c:v libx264 -threads 1 -preset veryslow -crf 30 \
  -g 30 -keyint_min 30 -sc_threshold 0 -pix_fmt yuv420p \
  -c:a aac -b:a 64k -ar 48000 -ac 1 \
  -movflags +faststart -map_metadata -1 \
  -metadata creation_time=1970-01-01T00:00:00Z \
  tiny-h264-aac.mp4
```

Different FFmpeg/x264 builds may encode equivalent synthetic media to
different bytes; the catalog pins the committed bytes.

Most remaining synthetic files are also `testsrc2`-derived (colour-chart
stills in PNG/JPEG/HEIC, a 48-tile 3072x2048 HEIF grid, a 6 s H.264+AAC clip,
a 12 s VP8 WebM, and identity/swap `.cube` LUTs), but their exact generation
commands were not archived before the files were committed; their integrity
is fixed by the catalog SHA-256, and their probed properties are recorded in
each entry's `notes`. The `embedded-xmp-acr-input.jpg` chart carries genuine
Adobe Camera Raw embedded metadata for import and rendering tests.

Camera video prefixes are stream-copy (`-c copy`) prefixes of the originals:
the bitstream, codec profile and color tags are the camera's own, only the
container is rewritten and trimmed. Regenerate with:

```bash
ffmpeg -v error -y -i C0003.MP4 -t 1   -c copy -map_metadata -1 -movflags +faststart canon-c0003-h264-1080p50.mp4
ffmpeg -v error -y -i DJI_20260808100433_0005_D.MP4 -t 1.5 -c copy -map_metadata -1 -movflags +faststart dji-0005-hevc-1080p60.mp4
ffmpeg -v error -y -i DJI_20260813015144_0013_D.MP4 -t 1 -c copy -map_metadata -1 -movflags +faststart dji-0013-hevc-4k30.mp4
```

Container bytes depend on the ffmpeg build; consumers pin probed properties,
not checksums, for the videos. The camera files retain their media payloads. Public copies of two iPhone
HDR files, one Canon CR2 and one DJI DNG have personal location or device
identifiers removed or neutralized. The original files are retained privately.
The catalog records the resulting file hashes and validation details.

CC0 test-library files are marked non-official and CC0-1.0.
GoPro's sample comes from its official SDK repository; retain the upstream
notices under `notices/`.

## External samples

The catalog may include `upstream-only` entries for optional locally obtained
files. Such files belong under the ignored `external/` paths. The current
revision publishes every catalogued sample through Git LFS.

## Scope

One frame per camera format provides a starting point for compatibility testing.
The catalog's native baseline records collection-time smoke results. Consumers
should test import, decode, rendering and export independently on their platforms.
Keep source bytes unchanged; use temporary copies for tests that edit metadata.
