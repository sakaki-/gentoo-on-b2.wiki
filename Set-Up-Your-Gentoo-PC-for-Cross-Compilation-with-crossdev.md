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

Now we can install the cross-toolchain itself. Since `crossdev` uses the first overlay it finds as home, you should start by setting up a custom location for it to use, as suggested [here](https://wiki.gentoo.org/wiki/Overlay#Using_crossdev). So, issue:

    gentoo_pc ~ # mkdir -p /usr/local/portage-crossdev/profiles 
    gentoo_pc ~ # echo local-crossdev > /usr/local/portage-crossdev/profiles/repo_name

Then, install `crossdev`, and `dosfstools`, if you don't already have them:

    gentoo_pc ~ # emerge --ask --verbose sys-devel/crossdev sys-fs/dosfstools

Next, let `crossdev` build a cross-toolchain for our target architecture, using 'stable branch' tools (`gcc` etc.):

    gentoo_pc ~ # PORTDIR_OVERLAY="/usr/local/portage-crossdev" crossdev --stable --target powerpc-e300c3-linux-gnu --genv "EXTRA_ECONF=--disable-libstdc++-v3"

It may complain about `/usr/local/portage-crossdev/metadata/layout.conf` not existing, but `crossdev` *will* create and populate the file for you, so don't worry. It may take a little time to run.

> Incidentally, the prefix use of `PORTDIR_OVERLAY` here is to avoid polluting the `/etc/portage/make.conf` file (since setting this variable is now deprecated, but is currently required for `crossdev`).

> Note: the use of `--genv "EXTRA_ECONF=--disable-libstdc++-v3"` is a workaround, as discussed in Gentoo [bug 582002](https://bugs.gentoo.org/582002); note that it will cause a number of `Invalid atom` warnings to be printed, but the build should complete.

Once this command completes, congratulations, you have a shiny new cross-compilation toolchain on your PC! Just one final step - ensure that your current overlays are also available when cross-emerging. Issue:

    gentoo_pc ~ # ln -s /etc/portage/repos.conf /usr/powerpc-e300c3-linux-gnu/etc/portage/repos.conf

## Next Steps

Now that you have a toolchain, you can make use of it to:
* compile a B2 kernel directly on your PC (see [[this guide|Build a B2 Kernel on your crossdev PC]]); and
* set up `distcc` so that your PC can act as a distributed compilation server for you B2 (see [[this guide|Set Up Your crossdev PC for Distributed Compilation with distcc]]).
