# install_python_in_venv_ubuntu
This repository provides step-by-step instructions to install a specific Python version from source and use it inside an isolated virtual environment (venv) on Ubuntu.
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

Check that important standard-library extensions are available:
```bash
python -c "import ssl, sqlite3, bz2, lzma, ctypes, tkinter, readline, decimal; print('All checks passed')"
```
> Run these checks while the virtual environment is active.

<br><br>

## 7. Upgrade pip & Install Packages
Upgrade pip inside the virtual environment:
```bash
python -m pip install --upgrade pip
```

For example, install common scientific and machine-learning packages:
```bash
python -m pip install numpy scipy pandas matplotlib scikit-learn
```
> These are example packages. Install only the libraries required by your project. Using `python -m pip` helps ensure that packages are installed into the currently active environment.

<br><br>

## 8. Deactivate the Environment
When you finish working:
```bash
deactivate
```
> Deactivation returns your shell to the system environment. Your virtual environment and installed packages remain available for the next time you activate it.

<br><br>

## 9. Important Notes
- Do not replace or manually modify Ubuntu's system Python. System tools may depend on it.
- Do not use `sudo pip install` to install project packages. Activate your venv and use `python -m pip` instead.
- A Python version compiled from source is installed under `/usr/local` by default and is not managed by Ubuntu's `apt` package manager. You must compile and install a newer version yourself when you want to update it.
- A virtual environment is associated with the Python interpreter used to create it. If you remove that interpreter or change to a different Python version, create a new venv.
- If an optional module is missing, install its corresponding development library, then clean and rebuild Python as described in the Troubleshooting section.

<br><br>

## 10. Troubleshooting

**Python command is not found**

Check whether the versioned executable exists:
```bash
/usr/local/bin/python3.13 --version
```
If this works, use the full path when creating the venv. You can also check whether `/usr/local/bin` is included in your `PATH`.

**An optional module cannot be imported**

The required development library may have been missing when Python was configured. Install the missing dependency, return to the Python source directory, and rebuild:
```bash
make distclean
./configure --enable-optimizations
make -j$(nproc)
sudo make altinstall
```

**pip is not available inside the virtual environment**

Activate the environment and run:
```bash
python -m ensurepip --upgrade
python -m pip install --upgrade pip
```

<br><br>

## References
- [Python 3.13 Downloads](https://www.python.org/downloads/)
- [Python Developer's Guide – Setup and Building](https://devguide.python.org/getting-started/setup-building/)
- [Python 3.13 – Configure and Build Options](https://docs.python.org/3.13/using/configure.html)
