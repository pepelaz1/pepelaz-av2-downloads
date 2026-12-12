# Pepelaz AV2 Decoder

Free download for 64-bit Windows 10 and 11. The installer lets you choose DirectShow, Media Foundation (MFT), and GStreamer independently. All three use dav2d for software decoding.

[Download the latest x64 installer](https://github.com/pepelaz1/pepelaz-av2-downloads/releases/latest)

- **DirectShow** includes a decoder filter and an AV2 IVF source for GraphStudioNext x64 and compatible applications.
- **Media Foundation** includes an MFT decoder and an AV2 IVF source for TopoEdit x64 and compatible applications.
- **GStreamer** includes the original Pepelaz IVF parser for AV02 files and a decoder that outputs NV12 or P010. Install the GStreamer MSVC x64 runtime separately. Follow the bundled `GStreamer/GStreamer.txt` instructions to load the plugin and open IVF files.

Run the installer as administrator. The package is for compatible media applications and does not add an AV2 file association or enable AV2 in the Windows Media Player app.

To uninstall, open Windows Settings, find **Pepelaz AV2 Decoder** in the installed apps list, and choose **Uninstall**. To remove an individual component, uninstall the package and rerun Setup with the components you want to keep.

Author: Vladimir Baldetskiy. Open to collaboration, custom development, and feature proposals. Contact `pepelaz101@gmail.com` or use [GitHub Issues](https://github.com/pepelaz1/pepelaz-av2-downloads/issues) for reproducible bug reports.

The installer includes the dav2d and Microsoft DirectShow Base Classes notices in its Licenses folder.
