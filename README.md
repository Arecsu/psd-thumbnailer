# psd-thumbnailer

GNOME thumbnailer for PSD/PSB files, with smart fallback for large files over network mounts.

## How it works

- **Local files**: uses ImageMagick to render a full-quality thumbnail from the image data
- **Remote files < 300 MB**: same as local, uses ImageMagick
- **Remote files > 300 MB**: extracts the embedded Photoshop thumbnail via exiftool (instant, but limited to ~160px source)

Network mounts are detected automatically (CIFS/SMB, NFS, SSHFS, rclone).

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
