pkgname=(lvm2 device-mapper)
pkgver=2.03.34
pkgrel=1
arch=('x86_64')
url="https://sourceware.org/lvm2/"
license=('GPL-3.0-or-later')
makedepends=(
    'systemd'
    'libaio'
)
source=(https://sourceware.org/ftp/lvm2/LVM2.${pkgver}.tgz)
sha256sums=(3f4e78e7d6c49228b4d173ea08ebe158873d54457fba7d31d2abebdddd0e75b9)

build() {
    cd LVM2.${pkgver}

    local configure_args=(
        --enable-cmdlib
        --enable-pkgconfig
        --enable-udev_sync
        --with-usrlibdir=/usr/lib64
        ${configure_options}
    )

    PATH+=:/usr/sbin ./configure "${configure_args[@]}"

    make
}

package_device-mapper() {
    pkgdesc="Device mapper userspace library and tools"
    url="http://sourceware.org/dm/"
    depends=(
        'glibc'
        'systemd-libs'
    )

    cd LVM2.${pkgver}

    make DESTDIR=${pkgdir} install_device-mapper

    make DESTDIR=${pkgdir} install_systemd_units

    rm -f ${pkgdir}/usr/lib/systemd/system/{blk-availability.service,lvm*}
}

package_lvm2() {
    pkgdesc="Logical Volume Manager 2 utilities"
    depends=(
        'bash'
        "device-mapper>=${pkgver}"
        'libaio'
        'readline'
        'systemd-libs'
        'util-linux-libs'
    )
    backup=(
        etc/lvm/lvm.conf
        etc/lvm/lvmlocal.conf
    )
    options=('!makeflags')

    cd LVM2.${pkgver}

    make DESTDIR=${pkgdir} install_lvm2

    install -d ${pkgdir}/etc/lvm/{archive,backup}

    make DESTDIR=${pkgdir} install_systemd_units

    rm -f ${pkgdir}/usr/lib/systemd/system/dm-*

    make DESTDIR=${pkgdir} install_systemd_generators

    sed -e '/locking_dir =/{s/#//;s/var/run/}' \
        -i ${pkgdir}/etc/lvm/lvm.conf
}
