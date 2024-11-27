### 1. Enable touchpad tapping, natural scrolling
If you use a laptop, you might want to enable tap-to-click and natural scrolling to make navigating with the touchpad easier. Just 👇
- Copy this command, open your terminal.
- Paste into your terminal then hit enter.
```sh
sudo mkdir -p /etc/X11/xorg.conf.d && sudo tee <<'EOF' /etc/X11/xorg.conf.d/90-touchpad.conf 1> /dev/null
Section "InputClass"
    Identifier "touchpad"
    Driver "libinput"
    MatchIsTouchpad "on"
    Option "Tapping" "on"
    Option "TappingButtonMap" "lmr"
    Option "NaturalScrolling" "true"
EndSection
EOF
```