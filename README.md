# AX1800 / Redmi AX5 patches

Export of branch `ax1800-nss-main` from `ThatzOkay/openwrt`. The base commit is in `nss-main/BASE`.

Apply:

    git checkout <base commit>
    git am nss-main/*.patch

Re-export:

    git format-patch -o nss-main <base commit>..ax1800-nss-main
