# Starlight GRUB 🌙

An anime night-sky GRUB theme for a **Fedora + Windows 11** dual boot: moonlit sakura scenery, icons, smooth fonts, a countdown bar, rotating quotes and a shuffling background folder.

Built and tested on Fedora 45 (GRUB 2.12, BLS entries, Btrfs, UEFI) on an Acer One Z14-55N. **Only tested on that one machine.**

## Preview

Photos of the real menu (colours enhanced, not AI-edited). The background changes on every shuffle.

![Starlight GRUB, night village](docs/menu-night-village.jpg)
![Starlight GRUB, moon and pagoda](docs/menu-moon-pagoda.jpg)

## Features
- Full-screen background and translucent panel with a cyan selection highlight
- Windows 11 listed first and booted by default after 5 seconds
- Rotating two-line quotes and a random background on each Fedora boot/shutdown
- Fedora BLS entries stay dynamic (nothing hard-coded), old kernels can be hidden reversibly

## Warnings
- **Secure Boot must be off.** GRUB refuses to load unsigned `.pf2` fonts under Secure Boot (`prohibited by secure boot policy`). Without the fonts, the theme falls back to a blocky font.
- After I turned Secure Boot off, Windows asked me to re-verify my Microsoft account. Keep your BitLocker recovery key somewhere safe.
- **Back up before you start** (`/etc/default/grub`, `/boot/grub2/grub.cfg`, `efibootmgr -v` output).
- Use at your own risk. Do not reinstall GRUB or touch the Windows Boot Manager for this theme.

## Requirements
Fedora with GRUB 2.12 and BLS, `ImageMagick`, `python3`, Noto Sans, and a folder of 16:9 images (1920x1080 or larger).

## Install
1. **Copy the theme and generate fonts**
   ```bash
   T=/boot/grub2/themes/starlight
   sudo mkdir -p $T/icons
   sudo cp theme/* $T/
   FONT=$(fc-match -f '%{file}' "Noto Sans"); BOLD=$(fc-match -f '%{file}' "Noto Sans:bold")
   for s in 16 22 26 30; do sudo grub2-mkfont -s $s -o $T/font_$s.pf2 "$FONT"; done
   sudo grub2-mkfont -s 26 -o $T/font_bold_26.pf2 "$BOLD"
   sudo strings -n 6 $T/font_bold_26.pf2 | grep -m1 "Noto Sans .* 26"   # must match selected_item_font in theme.txt
   ```
2. **Icons** (32-bit RGBA PNGs, GRUB mishandles palette PNGs). The icon names are the entry classes:
   ```bash
   sudo magick /usr/share/icons/hicolor/256x256/apps/fedora-logo-icon.png -filter Lanczos -resize 56x56 -strip PNG32:$T/icons/fedora.png
   sudo magick -size 224x224 xc:none -fill "#1a8fe8" -draw "rectangle 9,9 107,107" -draw "rectangle 117,9 215,107" -draw "rectangle 9,117 107,215" -draw "rectangle 117,117 215,215" -filter Lanczos -resize 56x56 -strip PNG32:$T/icons/windows.png
   ```
3. **Background:** put images in a folder, set `SRC` in `scripts/starlight-bg`, then install the scripts:
   ```bash
   sudo install -m 755 scripts/starlight-bg scripts/starlight-quote /usr/local/sbin/
   sudo mkdir -p /etc/starlight-grub && sudo cp scripts/quotes.txt /etc/starlight-grub/
   sudo cp systemd/*.service /etc/systemd/system/
   sudo mkdir -p /etc/systemd/system/starlight-quote.service.d
   sudo cp systemd/quote-shutdown.conf /etc/systemd/system/starlight-quote.service.d/shutdown.conf
   sudo systemctl daemon-reload
   sudo systemctl enable --now starlight-bg.service starlight-quote.service
   ```
4. **Windows entry:** find your EFI UUID with `findmnt -no UUID /boot/efi`, put it into `scripts/09_windows`, then:
   ```bash
   sudo install -m 755 scripts/09_windows /etc/grub.d/09_windows
   ```
5. **`/etc/default/grub`**
   ```ini
   GRUB_TIMEOUT=5
   GRUB_DEFAULT="Windows 11"
   GRUB_TERMINAL_OUTPUT="gfxterm"
   GRUB_TIMEOUT_STYLE=menu
   GRUB_GFXMODE=1920x1080,auto
   GRUB_GFXPAYLOAD_LINUX=keep
   GRUB_THEME=/boot/grub2/themes/starlight/theme.txt
   GRUB_DISABLE_OS_PROBER=true
   ```
   ```bash
   sudo grub2-editenv - unset menu_auto_hide
   sudo grub2-mkconfig -o /boot/grub2/grub.cfg
   ```

## Problems I hit (and the fixes)
1. **AI mockups can't be backgrounds:** the menu was baked in, so I needed a clean wallpaper.
2. **Menu auto-hid:** `GRUB_TIMEOUT_STYLE=menu` plus unsetting `menu_auto_hide`.
3. **Windows could vanish on regenerate:** Fedora disables os-prober, so I use my own `09_windows` entry.
4. **Grey box while Fedora loads:** styled `terminal-box` in the theme.
5. **Blue-blob icons and jagged corners:** palette PNGs, regenerated as `PNG32:`.
6. **Overlapping rows:** `item_spacing` must clearly exceed `item_padding`.
7. **Blocky text:** not a path problem, **Secure Boot blocked the fonts** (`lsfonts` at the GRUB prompt showed only Unifont).
8. **`grub_strtoull: unrecognized number`:** GRUB rejects decimal percentages like `11.5%`.
9. **Layout tuning:** panel size, hint strip, countdown bar and quote wrapping took several test boots.
10. **Windows as default:** pinned by title in `/etc/default/grub`, because `grub2-set-default` gets reset by kernel updates.
11. **Hidden old kernels:** moved BLS files to `/boot/loader/entries.hidden/` (reversible).
12. **GRUB can't animate:** rotating quotes and a shuffling background instead.

## Rollback
Restore your backed-up `/etc/default/grub` and `grub.cfg`, remove `/etc/grub.d/09_windows`, move files back from `entries.hidden`, run `sudo grub2-mkconfig -o /boot/grub2/grub.cfg`.

## Notes
- Fedora and Windows logos are trademarks of their owners and are **not included**; generate the icons as shown above.
- Backgrounds are not included. Use images you have the rights to.
- Built step by step with help from an AI assistant (Claude).

## License
MIT, see `LICENSE`.
