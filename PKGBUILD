pkgname=libcanberra
pkgver=0.30+r2+gc0620e4
pkgrel=1
pkgdesc="A small and lightweight implementation of the XDG Sound Theme Specification"
arch=('x86_64')
url="https://0pointer.net/lennart/projects/libcanberra/"
license=('LGPL-2.1-or-later')
depends=(
    'alsa-lib'
    'libpulse'
    'libtool'
    'libvorbis'
    'sound-theme-freedesktop'
)
makedepends=(
    'git'
    'gtk-doc'
    'gtk3'
)
options=('libtool')
source=(git+https://git.0pointer.net/clone/libcanberra.git#commit=c0620e432650e81062c1967cc669829dbd29b310
    40-libcanberra-gtk-module.sh
    libcanberra-multi-backend.patch)
sha256sums=(932416228e1e92996836e8dcb14882f91d3924b6aafaf9f09bac971a563857b1
    a0d0b135d3fea5c703a5f84208b79d66f671b082ae85f67b629ee2568a7ddc30
    de146cae3e40a16b38c8edb4f1a3a423c64eb9c5000e36c316b677e9909c9b06)

pkgver() {
    cd ${pkgname}

    git describe --tags | sed 's/^v//;s/[^-]*-g/r&/;s/-/+/g'
}

prepare() {
    cd ${pkgname}

    # https://bugs.archlinux.org/task/71341
    # https://bugs.freedesktop.org/show_bug.cgi?id=51662
    git apply -3 ${srcdir}/libcanberra-multi-backend.patch

    ./autogen.sh
}

build() {
    cd ${pkgname}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --with-builtin=dso
        --enable-null
        --disable-oss
        --enable-alsa
        --enable-pulse
        --with-systemdsystemunitdir=/usr/lib/systemd/system
        --enable-gtk-doc
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install

    rm ${pkgdir}/usr/lib64/*.la
    rm ${pkgdir}/usr/lib64/gtk-3.0/modules/*.la

    # FS#52370: Remove login, logout and system-ready sounds.
    # We have no sound themes that include these so do not play them.
    rm -r ${pkgdir}/usr/share/{gnome,gdm}

    install -Dt ${pkgdir}/etc/X11/xinit/xinitrc.d ${srcdir}/40-libcanberra-gtk-module.sh
}
