# Installation

This page contains installation instructions for every supported OS.

## Windows

![sui-probe on Windows 7](https://user-images.githubusercontent.com/44648612/221360030-b7f602eb-d6a0-40e3-98e3-96b9ebdf5d6d.png)

Sui probe was tested on Windows 7 and Windows 11.

1) Go to [releases page][release-page]
2) Download a sui-probe for windows, filename should be like this: `sui-probe-VERSION-windows-amd64.zip`
3) Unzip it and run the `sui-probe.exe`
4) Navigate to `localhost:1323` and use your very own sui node checker!

## NetBSD

![sui-probe on NetBSD 10 Beta](https://user-images.githubusercontent.com/44648612/221370491-64342c1e-4abc-4f29-8812-afb6e8c6644b.png)

1) Go to [releases page][release-page]
2) Download a sui-probe for netbsd, filename should be like this: `sui-probe-VERSION-netbsd-amd64.tar.gz`
3) Unpack it using `tar -xf ./sui-probe-VERSION-netbsd-amd64.tar.gz`
4) Move it to `/usr/bin` so it can be accessible from user side
5) Run `sui-probe`


[release-page]: https://github.com/hypeinfra/sui-probe/releases/latest