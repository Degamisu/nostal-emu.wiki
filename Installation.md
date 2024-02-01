## Installation

> [!NOTE]
> Currently, `nostal-emu` only supports `debian` and `ubuntu` builds.
> 
> Released binary builds are in the `releases` tab!

---

### Prerequisites

**Install Necessary Dependencies**

If you are unfamiliar with `qt`, qt is a GUI framework that makes this process easier!

This `bash` script will install the necessary dependencies, like `qt`.

```bash
sudo apt-get update
sudo apt-get install qtbase5-dev
```

**Clone `Nostal`**

This is where you clone Nostal, or take the source code and download it on to your computer.

> [!TIP]
> Install `git-cli` before running this script. 

```bash
git clone https://github.com/Degamisu/nostal-emu
cd nostal-emu
```

---

### Building

**Build Directory**

This is the directory where CMAKE will build!

```bash
mkdir build
cd build
```

**Build**

This is the real building process using `cmake`.

> [!TIP]
> Install `cmake` before running this, otherwise it will not work.

```bash
cmake ..
make
```

**Run**

And to top it all off, you can run the executable with this bash command.

```bash
./nostal-emu
```