# imageio-native

[![CI](https://github.com/ghosthack/imageio-native/actions/workflows/ci.yml/badge.svg)](https://github.com/ghosthack/imageio-native/actions/workflows/ci.yml) [![Javadocs](https://javadoc.io/badge/io.github.ghosthack/imageio-native.svg)](https://javadoc.io/doc/io.github.ghosthack/imageio-native) [![Maven Central](https://img.shields.io/maven-central/v/io.github.ghosthack/imageio-native)](https://central.sonatype.com/artifact/io.github.ghosthack/imageio-native)

Makes Java's `ImageIO.read()` open HEIC, AVIF, WebP, JPEG 2000, JPEG XL, camera RAW, PSD, EXR and more, using the
decoders built into macOS and Windows. Add the JAR; there is no JNI and nothing to register. Needs Java 26 or
newer.

It only decodes. For video, it returns one still frame.

## Quick start

```xml
<dependency>
    <groupId>io.github.ghosthack</groupId>
    <artifactId>imageio-native</artifactId>
    <version>2.1.1</version>
</dependency>
```

Run with `--enable-native-access=ALL-UNNAMED`, then use ImageIO as usual:

```java
BufferedImage img = ImageIO.read(new File("photo.heic"));
```

## Modules

All use the group `io.github.ghosthack` and version `2.1.1`. Nothing below is included in `imageio-native` except
the Apple and Windows picture modules.

| Artifact | Works on | Decodes with | Install first |
|---|---|---|---|
| `imageio-native-apple` | macOS | Apple ImageIO, 60+ formats | |
| `imageio-native-windows` | Windows 10+ | Windows Imaging Component, 30+ formats | [codecs](#windows-codecs) |
| `imageio-native-vips` | macOS, Windows, Linux | [libvips](https://www.libvips.org/): HEIC, AVIF, WebP, JPEG 2000, PDF, SVG, EXR, FITS and more | `vips` (Homebrew, MacPorts) or `libvips-dev` (apt) |
| `imageio-native-magick` | macOS, Windows, Linux | [ImageMagick 7](https://imagemagick.org/), 200+ formats | `imagemagick` (Homebrew), `ImageMagick7` (MacPorts) or `libmagickwand-7-dev` (apt) |
| `imageio-native-video` | macOS, Windows | AVFoundation or Media Foundation, one frame | |
| `imageio-native-video-ffmpeg` | macOS ARM64, Windows x64, Linux x64 | bundled FFmpeg 8.1.2, one frame | |

What opens depends on the codecs on the machine:

- **macOS and Windows:** HEIC, HEIF, AVIF, WebP, ICO, CUR, DDS, and camera RAW such as DNG, CR2, CR3, NEF and ARW.
- **macOS only:** JPEG 2000, JPEG XL, PSD, OpenEXR, Radiance HDR, DICOM, ICNS, TGA, SGI, PBM/PGM/PPM, PICT, MPO,
  KTX, KTX2, ASTC, PVR and ATX.
- **Windows only:** JPEG-XR (JXR/WDP/HDP).

### Windows codecs

HEIC needs [HEVC Video Extensions](https://apps.microsoft.com/detail/9nmzlz57r3t7) and AVIF needs
[AV1 Video Extensions](https://apps.microsoft.com/detail/9mvzqvxjbq9v), both from the Microsoft Store. WebP
(Windows 10 1809+) and JPEG-XR are built in. To see what is installed:

```powershell
Get-AppxPackage -Name *hevc*   # HEIC/HEIF
Get-AppxPackage -Name *av1*    # AVIF
```

These codecs cannot decode images smaller than 8×8 pixels and fail with `E_INVALIDARG`.

## Video frames

`ImageIO.read(new File("clip.mp4"))` returns a poster frame. For more control:

```java
BufferedImage thumb = VideoFrameExtractor.extractThumbnail(Path.of("clip.mp4"));
BufferedImage frame = VideoFrameExtractor.extractFrame(Path.of("clip.mp4"), Duration.ofSeconds(30));
VideoInfo info = VideoFrameExtractor.getInfo(Path.of("clip.mp4")); // size, duration, codec, frame rate
```

Frames and sizes are as displayed, with rotation applied. FFmpeg returns the first frame at or after the time you
ask for; AVFoundation returns one near it.

The FFmpeg libraries are LGPL builds. To use your own FFmpeg 8.x, set `-Dffmpegffm.libdir=/path/to/libs` or
`FFMPEG_FFM_LIBDIR`.

## Choosing a decoder

A module you add handles every input it can decode, including formats Java already reads, such as JPEG. If two
modules can decode a file, libvips, ImageMagick and FFmpeg win over the system decoders. There is no retry if the
chosen decoder fails.

To choose differently, call this once before using ImageIO:

```java
import io.github.ghosthack.imageio.common.ImageIoRouting;

ImageIoRouting.configure(routes -> routes
        .prefer("heic", "windows")   // apple, windows, vips, magick or ffmpeg
        .preferHost("png"));         // leave it to Java
```

The full rules are in [docs/routing.md](docs/routing.md).

## Java modules

Require `io.github.ghosthack.imageio`, and `io.github.ghosthack.imageio.video` for video. Then allow native access
only for what you use:

| Backend | `--enable-native-access` value |
|---|---|
| Apple images | `io.github.ghosthack.panama.media.corefoundation,io.github.ghosthack.panama.media.cgimage` |
| Apple video | `io.github.ghosthack.panama.media.corefoundation,io.github.ghosthack.panama.media.avfoundation` |
| Windows images | `io.github.ghosthack.panama.media.core,io.github.ghosthack.panama.media.comruntime,io.github.ghosthack.panama.media.wic` |
| Windows video | `io.github.ghosthack.panama.media.core,io.github.ghosthack.panama.media.comruntime,io.github.ghosthack.panama.media.mediafoundation` |
| libvips | `io.github.ghosthack.imageio.vips` |
| ImageMagick | `io.github.ghosthack.imageio.magick` |
| FFmpeg | `ffmpeg.ffm` |

## Good to know

- Pictures come back upright: EXIF rotation is applied.
- Regions, subsampling and target sizes in `ImageReadParam` work. Asking for progressive passes throws
  `IIOException`.
- Apple and libvips refuse images above 256 megapixels (`-Dimageio.native.maxPixels=<pixels>`). Every reader
  refuses working memory above 512 MiB (`-Dimageio.native.maxIntermediateBytes=<bytes>`).

More in [docs/behavior.md](docs/behavior.md).

## Building

Needs Java 26+ and Maven 3.9+.

```sh
mvn clean test                        # compile + test
mvn install -DskipTests               # install to local repo
mvn -f example-consumer/pom.xml test  # example app
```

Scripts in `scripts/` regenerate the test files. To release, see [docs/releasing.md](docs/releasing.md).

## License

[MIT](LICENSE)
