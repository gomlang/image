# jpeg

`ecosystem::image::jpeg` decodes JPEG and encodes baseline JPEG in GoML. Baseline and progressive
JPEG decoding supports grayscale, RGB, YCbCr, CMYK and YCCK images, component
subsampling and restart intervals. Arithmetic-coded, lossless and higher-bit-depth
JPEG variants are not supported.
For supported 8-bit frames, DC difference categories above 11 and AC magnitude
categories above 10 are rejected before reading their additional bits, following
[ITU-T T.81 Annex F](https://www.w3.org/Graphics/JPEG/itu-t81.pdf), Tables F.1/F.2.

`decode(bytes)`, `decode_with_limits(bytes, codecs::Limits)` and `encode(image)`
return the parent image package's `Result` and `Error` types. `JpegCodec`
implements `image::Codec`. `JpegCodec::standard()` uses quality 85 and white as
the alpha background. `JpegCodec::new(limits, quality, background)` accepts
quality 1 through 100 and requires an opaque `color::Rgba8` background.
`limits()` and `quality()` expose the selected settings.

`decode_interpolated_components(bytes)` returns a `ComponentImage` with dimensions,
channel count, optional Adobe APP14 transform and interleaved samples in JPEG
frame order. It applies the same inverse transform and upsampling as
`decode_interpolated`, leaving color conversion to the caller. For example,
a PDF reader can apply its own CMYK profile and component decode ranges.

`decode_interpolated(bytes)` opts into centered chroma interpolation and the
fixed-point inverse transform and color conversion used by zune-jpeg 0.5.15.
It uses the standard decoding limits. For twofold subsampling it blends the
nearest sample with its neighbor in a 3:1 ratio, rounding vertically before
horizontally. Larger sampling ratios use nearest samples. The original
`decode`, `decode_with_limits`, and `JpegCodec` keep their existing pixel values.

JPEG cannot carry alpha. Before encoding, premultiplied pixels are composited
against the selected background in encoded sRGB byte space, without linear-light
conversion. Decoded pixels are opaque. Source rectangles may have any supported
origin; decoded images always start at `(0, 0)`. Empty images cannot be encoded.
JPEG encoding is lossy, including at quality 100.

The shared [`codecs::Limits`](../codecs/README.md) checks the encoded input and
header dimensions before decoding or allocating the output pixel buffer. Output
writes are bounded. EXIF orientation is not applied; EXIF, ICC, comments and other
metadata are not preserved. Color management is not performed. The decoder can
accept trailing data after a completed JPEG; use a container-level framing check
when a protocol requires an exact datastream boundary.

The default integer transforms and Huffman coding follow Go's `image/jpeg`
implementation. See [third-party notices](../THIRD_PARTY_NOTICES.md) for
attribution. The optional reconstruction path adapts zune-jpeg under its
[MIT license](LICENSE-zune-jpeg.txt). No native adapter or external codec
library is required.
