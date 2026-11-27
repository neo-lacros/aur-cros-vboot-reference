# Maintainer: ChromiumOS Arch Decoupling Project

pkgname=cros-vboot-reference
pkgver=1.0.3186
pkgrel=1
pkgdesc='ChromiumOS verified boot reference tools and host library (libvboot_host, futility, cgpt, crossystem)'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform/vboot_reference'
license=('BSD-3-Clause')
depends=(
  'flashrom'
  'glibc'
  'libarchive'
  'libzip'
  'openssl'
  'util-linux-libs'
)
makedepends=(
  'git'
  'nss'
  'pkgconf'
)
optdepends=(
  'nss: PKCS#11 signing support via dlopen'
)
options=('staticlibs' '!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/tree/src/platform/vboot_reference" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/tree/src/platform/vboot_reference"
    elif [[ -d "${CROS_LOCAL_SRC}/src/platform/vboot_reference" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/src/platform/vboot_reference"
    elif [[ -d "${CROS_LOCAL_SRC}/platform/vboot_reference" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/platform/vboot_reference"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=(
    '0001-openssl4-deprecated-declarations.patch'
    '0002-libflashrom-upstream-compat.patch'
    '0003-hostlib-ldlibs-order.patch'
  )
  sha256sums=(
    '72a878b8a367bb0daa4cd9d7de2d5b880aeaffc8a014231cb5c5bc0df2477aca'
    '0c126539ea0ebb2f0c9d6f33fb4e634431910e6829091b558994ed58c55b0da7'
    '7fdc9ed4deaf2fe33bd4467ebadd93149286e8efa629a846ea2b9f100b3b01b0'
  )
else
  source=(
    'vboot_reference::git+https://chromium.googlesource.com/chromiumos/platform/vboot_reference.git#branch=main'
    '0001-openssl4-deprecated-declarations.patch'
    '0002-libflashrom-upstream-compat.patch'
    '0003-hostlib-ldlibs-order.patch'
  )
  sha256sums=(
    'SKIP'
    '72a878b8a367bb0daa4cd9d7de2d5b880aeaffc8a014231cb5c5bc0df2477aca'
    '0c126539ea0ebb2f0c9d6f33fb4e634431910e6829091b558994ed58c55b0da7'
    '7fdc9ed4deaf2fe33bd4467ebadd93149286e8efa629a846ea2b9f100b3b01b0'
  )
fi

prepare() {
  local src_dir="${srcdir}/vboot_reference"
  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    src_dir="${_local_src_dir}"
  fi

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"
  tar -C "${src_dir}" --exclude='./.git' -cf - . | tar -C "${srcdir}/work" -xf -

  cd "${srcdir}/work"
  patch -Np1 -i "${srcdir}/0001-openssl4-deprecated-declarations.patch"
  patch -Np1 -i "${srcdir}/0002-libflashrom-upstream-compat.patch"
  patch -Np1 -i "${srcdir}/0003-hostlib-ldlibs-order.patch"
}

build() {
  cd "${srcdir}/work"
  # vboot_reference manages its own strict compiler flags.
  unset CFLAGS

  rm -rf "${srcdir}/build"
  mkdir -p "${srcdir}/build"

  make -j"$(nproc)" -C "${srcdir}/work" \
    SRCDIR="${srcdir}/work" \
    BUILD="${srcdir}/build" \
    LIBDIR=lib \
    ARCH=x86_64 \
    TPM2_MODE=1 \
    USE_FLASHROM=1 \
    HAVE_CROSID=0 \
    USE_AVB=0 \
    all "${srcdir}/build/vboot_host.pc" "${srcdir}/build/default/vboot_reference"
}

check() {
  cd "${srcdir}/work"
  unset CFLAGS

  # Verify pkg-config metadata & header/library linkage against vboot_host.
  rm -rf "${srcdir}/check_stage"
  mkdir -p "${srcdir}/check_stage/include/vboot" "${srcdir}/check_stage/lib/pkgconfig"
  cp -a "${srcdir}/work/host/include/"*.h \
    "${srcdir}/work/firmware/2lib/include/2crypto.h" \
    "${srcdir}/work/firmware/2lib/include/2recovery_reasons.h" \
    "${srcdir}/work/firmware/2lib/include/2sysincludes.h" \
    "${srcdir}/work/firmware/include/gpt.h" \
    "${srcdir}/work/firmware/include/tlcl.h" \
    "${srcdir}/work/firmware/include/tss_constants.h" \
    "${srcdir}/work/firmware/include/tpm1_tss_constants.h" \
    "${srcdir}/work/firmware/include/tpm2_tss_constants.h" \
    "${srcdir}/check_stage/include/vboot/"
  cp -a "${srcdir}/build/libvboot_host.so" "${srcdir}/check_stage/lib/"
  sed \
    -e "s|^prefix=.*|prefix=${srcdir}/check_stage|" \
    "${srcdir}/build/vboot_host.pc" > "${srcdir}/check_stage/lib/pkgconfig/vboot_host.pc"

  PKG_CONFIG_PATH="${srcdir}/check_stage/lib/pkgconfig" pkg-config --cflags --libs vboot_host >/dev/null
  cat > "${srcdir}/check_vboot_host.c" <<'EOF'
#include <vboot/vboot_host.h>
#include <string.h>
int main(void) {
  Guid g;
  if (GptStrToGuid("C12A7328-F81F-11D2-BA4B-00A0C93EC93B", &g) != 0)
    return 1;
  if (GuidIsZero(&g))
    return 2;
  return 0;
}
EOF
  ${CC:-gcc} -Wall -Wextra \
    $(PKG_CONFIG_PATH="${srcdir}/check_stage/lib/pkgconfig" pkg-config --cflags vboot_host) \
    "${srcdir}/check_vboot_host.c" \
    $(PKG_CONFIG_PATH="${srcdir}/check_stage/lib/pkgconfig" pkg-config --libs vboot_host) \
    -Wl,-rpath,"${srcdir}/check_stage/lib" \
    -o "${srcdir}/check_vboot_host"
  "${srcdir}/check_vboot_host"

  # Run upstream unit test suites (excluding cbfstool_tests which requires coreboot cbfstool).
  make -j"$(nproc)" -C "${srcdir}/work" \
    SRCDIR="${srcdir}/work" \
    BUILD="${srcdir}/build" \
    LIBDIR=lib \
    ARCH=x86_64 \
    TPM2_MODE=1 \
    USE_FLASHROM=1 \
    HAVE_CROSID=0 \
    USE_AVB=0 \
    runcgpttests \
    run2tests \
    "${srcdir}/build/tests/libvboot_host_def.txt" \
    "${srcdir}/build/tests/libvboot_host_undef.txt"

  "${srcdir}/build/tests/gpt_misc_tests"
  "${srcdir}/build/tests/subprocess_tests"
  "${srcdir}/build/tests/tpm2_marshaling_tests"
  "${srcdir}/build/tests/futility/test_file_types"
  "${srcdir}/build/tests/futility/test_fmap"
  "${srcdir}/build/tests/futility/test_not_really"
  "${srcdir}/build/tests/futility/test_misc"
  rm -rf "${srcdir}/work/tests/futility/data_copy"
  BUILD_RUN="${srcdir}/build" "${srcdir}/work/tests/vhost_reference.sh" \
    "${srcdir}/build/tests/libvboot_host_def.txt" \
    "${srcdir}/build/tests/libvboot_host_undef.txt"

  truncate -s 4M "${srcdir}/check_gpt.img"
  "${srcdir}/build/cgpt/cgpt" create "${srcdir}/check_gpt.img"
  "${srcdir}/build/cgpt/cgpt" show "${srcdir}/check_gpt.img" >/dev/null
  rm -f "${srcdir}/check_gpt.img"
  "${srcdir}/build/futility/futility" help >/dev/null
}

package() {
  # Libraries and pkg-config metadata
  install -Dm755 "${srcdir}/build/libvboot_host.so" "${pkgdir}/usr/lib/libvboot_host.so"
  install -Dm644 "${srcdir}/build/libvboot_host.a" "${pkgdir}/usr/lib/libvboot_host.a"
  install -Dm644 "${srcdir}/build/vboot_host.pc" "${pkgdir}/usr/lib/pkgconfig/vboot_host.pc"

  # Public headers (/usr/include/vboot)
  local _hdr
  for _hdr in \
    host/include/cgpt_params.h \
    host/include/crossystem.h \
    host/include/crossystem_vbnv.h \
    host/include/openssl_compat.h \
    host/include/vboot_host.h \
    firmware/2lib/include/2crypto.h \
    firmware/2lib/include/2recovery_reasons.h \
    firmware/2lib/include/2sysincludes.h \
    firmware/include/gpt.h \
    firmware/include/tlcl.h \
    firmware/include/tss_constants.h \
    firmware/include/tpm1_tss_constants.h \
    firmware/include/tpm2_tss_constants.h
  do
    install -Dm644 "${srcdir}/work/${_hdr}" "${pkgdir}/usr/include/vboot/$(basename "${_hdr}")"
  done

  # Compiled host tools
  install -Dm755 "${srcdir}/build/cgpt/cgpt" "${pkgdir}/usr/bin/cgpt"
  install -Dm755 "${srcdir}/build/futility/futility" "${pkgdir}/usr/bin/futility"
  install -Dm755 "${srcdir}/build/utility/crossystem" "${pkgdir}/usr/bin/crossystem"
  install -Dm755 "${srcdir}/build/utility/dumpRSAPublicKey" "${pkgdir}/usr/bin/dumpRSAPublicKey"
  install -Dm755 "${srcdir}/build/utility/tpmc" "${pkgdir}/usr/bin/tpmc"

  local _symlink
  for _symlink in \
    dump_fmap \
    dump_kernel_config \
    gbb_utility \
    vbutil_firmware \
    vbutil_kernel \
    vbutil_key \
    vbutil_keyblock
  do
    ln -s futility "${pkgdir}/usr/bin/${_symlink}"
  done

  # Utility scripts (board set matching Makefile UTIL_SCRIPT_NAMES_BOARD)
  local _util_script
  for _util_script in \
    chromeos-tpm-recovery \
    dev_debug_vboot \
    enable_dev_usb_boot \
    tpm-nvsize
  do
    install -Dm755 "${srcdir}/build/utility/${_util_script}" "${pkgdir}/usr/bin/${_util_script}"
  done

  # Signing scripts
  local _sign_script
  for _sign_script in \
    make_dev_firmware.sh \
    make_dev_ssd.sh \
    resign_firmwarefd.sh \
    swap_ec_rw \
    common_minimal.sh
  do
    install -Dm755 "${srcdir}/work/scripts/image_signing/${_sign_script}" \
      "${pkgdir}/usr/share/vboot/bin/${_sign_script}"
  done

  # Development keys
  local _devkey
  for _devkey in \
    arv_platform.keyblock \
    arv_platform.vbprivk \
    arv_platform.vbpubk \
    arv_root.vbpubk \
    cr50.pem \
    firmware_data_key.vbprivk \
    firmware_data_key.vbpubk \
    firmware.keyblock \
    installer_kernel_data_key.vbprivk \
    installer_kernel_data_key.vbpubk \
    installer_kernel.keyblock \
    kernel_data_key.vbprivk \
    kernel_data_key.vbpubk \
    kernel.keyblock \
    kernel_subkey.vbprivk \
    kernel_subkey.vbpubk \
    key_ec_efs.vbprik2 \
    key_ec_efs.vbpubk2 \
    key.versions \
    minios_kernel_data_key.vbprivk \
    minios_kernel_data_key.vbpubk \
    minios_kernel.keyblock \
    recovery_kernel_data_key.vbprivk \
    recovery_kernel_data_key.vbpubk \
    recovery_kernel.keyblock \
    recovery_key.vbprivk \
    recovery_key.vbpubk \
    root_key.vbprivk \
    root_key.vbpubk
  do
    install -Dm644 "${srcdir}/work/tests/devkeys/${_devkey}" \
      "${pkgdir}/usr/share/vboot/devkeys/${_devkey}"
  done

  # Defaults & license
  install -Dm644 "${srcdir}/build/default/vboot_reference" "${pkgdir}/etc/default/vboot_reference"
  install -Dm644 "${srcdir}/work/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
