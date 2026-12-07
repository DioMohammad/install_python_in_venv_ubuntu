# install_python_in_venv_ubuntu
This repository provides step-by-step instructions to install and use a specific Python version inside a virtual environment (venv) on Ubuntu.
<br><br>

# Steps:

## 1. Update System & Install Dependencies
Update the package index:
```bash
sudo apt update
```

Install the tools and development libraries required to compile Python:
```bash
sudo apt install -y build-essential pkg-config libssl-dev zlib1g-dev \
libncurses-dev libreadline-dev libsqlite3-dev libgdbm-dev \
libgdbm-compat-dev libbz2-dev libexpat1-dev liblzma-dev \
tk-dev libffi-dev uuid-dev wget
```
> These packages provide the compiler, build tools, and library headers needed for Python features such as SSL, compression, SQLite, readline, and Tkinter.

<br><br>

## 2. Download & Extract Python Source
Move to the temporary directory:
```bash
cd /tmp
```
> `/tmp` is a temporary directory on Linux. Its contents may be cleared when the system reboots, so it is a convenient place to download and extract source files.

Download and extract Python. Replace `3.13.13` with the version you need:
```bash
wget https://www.python.org/ftp/python/3.13.13/Python-3.13.13.tgz
tar -xf Python-3.13.13.tgz
```

<br><br>

## 3. Configure, Compile & Install Python
Enter the extracted source directory:
```bash
cd Python-3.13.13
```

Configure the build:
```bash
./configure --enable-optimizations
```
> `--enable-optimizations` enables Profile-Guided Optimization (PGO). It can improve runtime performance, but it increases the build time.

Compile Python:
```bash
make -j$(nproc)
```
> `-j$(nproc)` allows `make` to use the available CPU cores in parallel. If your system runs out of memory or becomes unresponsive, use a smaller number, such as `make -j2`.

Install Python:
```bash
sudo make altinstall
```
> Use `make altinstall` instead of `make install` to avoid replacing Ubuntu's default `python3` executable. With the default installation prefix, the versioned executable is installed at `/usr/local/bin/python3.13`.

<br><br>

## 4. Create a Virtual Environment
Move to your home directory:
```bash
cd ~
```

Create a virtual environment named `myenv`:
```bash
/usr/local/bin/python3.13 -m venv myenv
```
> You can choose any name for your virtual environment. A venv keeps project packages isolated from the system Python and from other projects. If you install another Python version, use its corresponding executable path.

<br><br>

## 5. Activate the Environment
```bash
source myenv/bin/activate
```
> After activation, your shell prompt usually displays the environment name. Python and pip commands will now use this virtual environment.

<br><br>

## 6. Verify Python Installation
Check the Python version:
```bash
python --version
```
Expected output for this example:
```text
Python 3.13.13
```

<br><br>

## 7. Upgrade pip
Upgrade pip inside the virtual environment:
```bash
python -m pip install --upgrade pip
```

<br><br>

## 8. Deactivate the Environment
When you finish working:
```bash
deactivate
```
> Deactivation returns your shell to the system environment. Your virtual environment and installed packages remain available for the next time you activate it.
