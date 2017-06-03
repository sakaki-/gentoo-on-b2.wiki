Leverage the power of your PC as a cross-compilation tool for your B2!

## Introduction

If you have a PC running Gentoo Linux, you can easily set it up for cross-compilation using the [`crossdev`](https://www.gentoo.org/proj/en/base/embedded/handbook/?part=1&chap=2#doc_chap2) tool: it can build B2-compatible binaries _much_ faster than the B2 itself can. For example, you can compile a kernel for your B2 in around 10 minutes on a modern PC.

It isn't hard to set up - all the steps you'll need are provided in this guide.

## Installing the gentoo-b2 Repository

As of version >=2.2.16 of Portage, my [custom Gentoo overlay](https://github.com/sakaki-/gentoo-b2-overlay) for the B2 is best installed via the new [plug-in sync system](https://wiki.gentoo.org/wiki/Project:Portage/Sync).

If you haven't already installed **git**(1), do so first:

    gentoo_pc ~ # emerge --ask --verbose dev-vcs/git

Next, create a custom `/etc/portage/repos.conf` entry for the [**gentoo-b2**](https://github.com/sakaki-/gentoo-b2-overlay) overlay, so Portage knows what to do. Make sure that `/etc/portage/repos.conf` exists, and is a directory. Then, fire up your favourite editor:

    gentoo_pc ~ # nano -w /etc/portage/repos.conf/gentoo-b2.conf

and put the following text in the file:
```
[gentoo-b2]

# Gentoo overlay for the Excito B2 miniserver
# Maintainer: sakaki (sakaki@deciban.com)

location = /usr/local/portage/gentoo-b2
sync-type = git
sync-uri = https://github.com/sakaki-/gentoo-b2-overlay.git
priority = 50
auto-sync = yes
```
Then run:

    gentoo_pc ~ # emaint sync --repo gentoo-b2

If you are running on the stable branch by default, allow **~\<your-pc-arch\>** keyword files from this repository. Make sure that `/etc/portage/package.accept_keywords` exists, and is a directory. Then issue: e.g.:

    gentoo_pc ~ # echo '*/*::gentoo-b2 ~amd64' >> /etc/portage/package.accept_keywords/gentoo-b2-repo

You should now be able to install packages from this repository on your PC! Do so now, to install the `buildkernel-b2` tool:

    gentoo_pc ~ # emerge --ask --verbose sys-kernel/buildkernel-b2

## Creating the Cross-Compilation Toolchain

If you haven't already done so, begin by emerging `crossdev` and `dosfstools` on your PC:
```console
gentoo_pc ~ # emerge --ask --verbose sys-devel/crossdev sys-fs/dosfstools
```

Next, since in the absence of any specific instructions `crossdev` [will use](https://wiki.gentoo.org/wiki/Overlay/Local_overlay#Crossdev) the lowest priority overlay it finds in `/etc/portage/repos.conf/` as home (almost certainly _not_ what you want!), we need to set up an overlay specifically for `crossdev`'s use (this only needs to be done once). Issue:
```console
gentoo_pc ~ # mkdir -pv /usr/local/portage-crossdev/{profiles,metadata}
gentoo_pc ~ # echo 'crossdev' > /usr/local/portage-crossdev/profiles/repo_name
gentoo_pc ~ # echo 'masters = gentoo' > /usr/local/portage-crossdev/metadata/layout.conf
gentoo_pc ~ # chown -R portage:portage /usr/local/portage-crossdev 
```
If your main Portage tree does not use checksummed manifests (and for avoidance of doubt, this will **not** apply to most users, who should therefore skip this step), you'll also need to issue:
```console
gentoo_pc ~ # echo 'thin-manifests = true' >> /usr/local/portage-crossdev/metadata/layout.conf
```

Next, create the file `/etc/portage/repos.conf/crossdev.conf` and edit it to contain the following text:
```ini
[crossdev]

location = /usr/local/portage-crossdev
priority = 10
masters = gentoo
auto-sync = no
```

Next, let `crossdev` build a cross-toolchain for our target architecture, using 'stable branch' tools (`gcc` etc.):

    gentoo_pc ~ # crossdev --stable --target powerpc-e300c3-linux-gnu --genv 'EXTRA_ECONF="--disable-libstdc++-v3"'

It may complain about `/usr/local/portage-crossdev/metadata/layout.conf` not existing, but `crossdev` *will* create and populate the file for you, so don't worry. It may take a little time to run.

> Note: the use of `--genv 'EXTRA_ECONF="--disable-libstdc++-v3"'` is a workaround, as discussed in Gentoo [bug 582002](https://bugs.gentoo.org/582002).

Once this command completes, congratulations, you have a shiny new cross-compilation toolchain on your PC! Just one final step - ensure that your current overlays are also available when cross-emerging, and that you have an appropriate profile in place. Issue:

    gentoo_pc ~ # ln -s /etc/portage/repos.conf /usr/powerpc-e300c3-linux-gnu/etc/portage/repos.conf
    gentoo_pc ~ # rm -f /usr/powerpc-e300c3-linux-gnu/etc/portage/make.profile
    gentoo_pc ~ # ln -s /usr/portage/profiles/default/linux/powerpc/ppc32/13.0 /usr/powerpc-e300c3-linux-gnu/etc/portage/make.profile

## Next Steps

Now that you have a toolchain, you can make use of it to:
* compile a B2 kernel directly on your PC (see [[this guide|Build a B2 Kernel on your crossdev PC]]); and
* set up `distcc` so that your PC can act as a distributed compilation server for you B2 (see [[this guide|Set Up Your crossdev PC for Distributed Compilation with distcc]]).
