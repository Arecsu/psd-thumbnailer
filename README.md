# psd-thumbnailer

GNOME thumbnailer for PSD/PSB files, with smart fallback for large files over network mounts.

## How it works

Uses **ImageMagick** to render a full-quality thumbnail, falling back to **exiftool** (extracting the embedded ~160px Photoshop preview) for large files where reading the full image data would be too slow:

- **Local**: ImageMagick up to 2.5 GB, exiftool above
- **Remote**: ImageMagick up to 300 MB, exiftool above

Network mounts (CIFS/SMB, NFS, SSHFS, rclone) are detected automatically.

## Dependencies

- [ImageMagick](https://imagemagick.org/) (7.x)
- [ExifTool](https://exiftool.org/)

## Install

```bash
sudo cp psd-thumbnailer /usr/local/bin/psd-thumbnailer
sudo chmod +x /usr/local/bin/psd-thumbnailer
sudo cp psd.thumbnailer /usr/share/thumbnailers/psd.thumbnailer
```

Then restart Nautilus:

```bash
nautilus -q
```
