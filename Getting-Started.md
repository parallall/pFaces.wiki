The following commands provide kickstart examples to get familiar with the `pfaces` CLI.
These examples assume you have already installed `pFaces` (so `pfaces` is on your `PATH`), built a kernel such as [AMYTISS](https://github.com/mkhaled87/pFaces-AMYTISS), and run the commands from the directory containing that kernel pack (or pass `@/path/to/kernel-pack` in `-k`).

More ready-to-run kickstart examples are available in the [pFacesExamples repository](https://github.com/parallall/pFacesExamples).

### Show the help menu

```bash
pfaces -h
```

### List all available CPU, GPU, and hardware accelerator devices

```bash
pfaces -CGH -l
```

### Run and profile a GPU kernel with a configuration file on device `#1`

```bash
pfaces -G -k amytiss.gpu -cfg path/to/config.cfg -p -d 1
```

### Run and profile using host-pinned shared memory (`-hm`) and on-the-fly kernel auto-tuning (`-t`)

*(Targeting multiple devices such as `-d 1,2` requires a multi-device license; with the pre-built demo license, use `-d 1` to target a single CPU or GPU device.)*

```bash
pfaces -CG -t -k amytiss -cfg path/to/config.cfg -p -d 1,2 -hm
```

### Run a CPU kernel across two devices with a fixed load-distribution ratio (`78%` / `22%`)

```bash
pfaces -C -k amytiss.cpu -cfg path/to/config.cfg -p -d 1,2 -f 0.78,0.22
```
