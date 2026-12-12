# BoxBox apt repository

This is the signed apt repository for [BoxBox](https://github.com/jR4dh3y/BoxBox).

## What users run

```bash
curl -fsSL https://jr4dh3y.github.io/boxbox-apt/boxbox-archive-keyring.gpg \
  | sudo tee /usr/share/keyrings/boxbox-archive-keyring.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/boxbox-archive-keyring.gpg] https://jr4dh3y.github.io/boxbox-apt stable main" \
  | sudo tee /etc/apt/sources.list.d/boxbox.list
sudo apt update && sudo apt install boxbox
```

It works on Ubuntu 24.04 and newer and Debian 13 and newer, because the app
needs glibc 2.39.

