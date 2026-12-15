# LBP2900 fixes in this fork

This branch carries fixes for a Canon LBP2900 (USB `04a9:2676`) that deviates
from the documented protocol. Without them the first job after power-on
prints and every following job hangs.

## What differs on this printer

| Observed behaviour | Fix |
|---|---|
| Never replies to `0xE0BA` (`SET_POWER_DOWN`), so the job dies with `CAPT: no reply from printer` | Command removed from the LBP2900/LBP3000 job prologue |
| Stays in "job active" (LED `0x57`) after `SetJobInfo2` flag 6 or 3, then ignores `GoOffline` and never resets its page counters for the next job | Job is closed with flag 4, which returns it to idle (LED `0x56`) |
| `PAPER_DELIVERY` status bit stays set after the first sheet | Job end waits for `Printed == last page` (120 s limit) instead of that bit |
| Does not reliably raise the "extended status changed" bit, so a multi-page job printed page 1 and then waited forever on stale page counters | LBP2900/LBP3000 always fetch the full extended status |
| Image is shifted down the page when the next page's data is sent while the current sheet is still in the engine (seen on multi-page jobs with dense pages) | Page epilogue waits for `Shipped` instead of `Printing` before returning; about 8 s per page |
| Page counters are not always reset by `GoOnline` | Host page number is biased by the printer's `Start` counter read at job begin |

The job epilogue now follows the Canon Linux driver order:
wait for the last page, `SetJobInfo2`, `ClearError`, `DiscardData`,
`GoOffline(JobID)`, `ReleaseUnit(JobID)`.

These changes are in the code paths shared with the LBP3000. They were only
tested on one LBP2900.

## Build and install (Debian 13, CUPS 2.4.10)

```sh
apt-get install -y cups cups-filters cups-ppdc cups-client avahi-daemon \
    git build-essential automake autoconf libtool pkg-config \
    libcups2-dev libcupsimage2-dev ghostscript poppler-utils

autoreconf -vif && ./configure && make -j2 && make ppd
install -o root -g root -m 755 src/rastertocapt /usr/lib/cups/filter/rastertocapt
mkdir -p /usr/share/ppd/captdriver && cp ppd/*.ppd /usr/share/ppd/captdriver/

# the CUPS libusb backend must own the device
echo "blacklist usblp" > /etc/modprobe.d/blacklist-usblp.conf
rmmod usblp 2>/dev/null

lpadmin -p LBP2900 -v "$(lpinfo -v | awk '/usb:\/\/Canon/{print $2; exit}')" \
    -P /usr/share/ppd/captdriver/CanonLBP-2900-3000.ppd \
    -o printer-is-shared=true -o PageSize=A4 -E
cupsctl --share-printers --remote-any
```

## CUPS USB backend

The upstream README asks for CUPS 2.4.17+ because of a race in the libusb
backend. On older CUPS, rebuild only the backend with the upstream fix:

```sh
sed -i 's/^Types: deb$/Types: deb deb-src/' /etc/apt/sources.list.d/debian.sources
apt-get update && apt-get build-dep -y cups && apt-get install -y dpkg-dev wget
apt-get source cups && cd cups-*/
wget https://github.com/OpenPrinting/cups/commit/ca92bf7fcf18e6e055c63ff701934b5d74b5d80d.patch
patch -p1 -i ca92bf7fcf18e6e055c63ff701934b5d74b5d80d.patch
./configure --libdir=/usr/lib && make -C cups && make -C backend usb

systemctl stop cups cups.socket cups.path
dpkg-divert --local --rename --divert /usr/lib/cups/backend/usb.distrib --add /usr/lib/cups/backend/usb
install -o root -g root -m 744 -s backend/usb /usr/lib/cups/backend/usb
systemctl start cups
```
