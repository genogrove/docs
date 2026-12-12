# Installation

This guide covers how to build and install genogrove for use in your projects.

:::::{tab-set}

::::{tab-item} {{ cpp_tab }}
:sync: cpp

This guide covers how to build and install genogrove for use in your projects.

### Prerequisites

Before building genogrove, ensure you have:

- **C++20 compatible compiler**
  \- GCC 13 or newer
  \- Clang 16 or newer
  \- Apple Clang 17 or newer (the project tests Apple Clang 17 and 21; older versions are no
  longer tested)
- **CMake 3.14 or higher**
- **htslib** (for compressed file support)
  \- On Ubuntu/Debian: `sudo apt-get install libhts-dev`
  \- On macOS with Homebrew: `brew install htslib`
  \- On other systems: Build from source at <https://github.com/samtools/htslib>
- **zlib** and **pkg-config** (CMake finds htslib through `pkg-config`)
  \- On Ubuntu/Debian: `sudo apt-get install zlib1g-dev pkg-config`
  \- On macOS with Homebrew: `brew install pkg-config` (zlib comes with the system)

### Building from Source

1. Clone the repository:

   ```bash
   git clone https://github.com/genogrove/genogrove.git
   cd genogrove
   ```

2. Create a build directory and configure:

   ```bash
   cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
   cmake --build build
   ```

3. (Optional) Run tests:

   ```bash
   # BUILD_TESTING is ON by default; the option is written here to make that visible
   cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON
   cmake --build build
   cd build
   ctest -C Release
   ```

### Using in Your Project

#### CMake Integration

If you're using CMake, add genogrove to your project:

**Option 1: Install, then `find_package`**

```bash
# From the build directory. Add --prefix <dir> to install somewhere else than /usr/local.
sudo cmake --install .
```

This installs the library to `<prefix>/lib`, the headers to `<prefix>/include/genogrove/...` and the
CMake package files to `<prefix>/lib/cmake/genogrove`. Then in your `CMakeLists.txt`:

```cmake
find_package(genogrove 0.28 CONFIG REQUIRED)

add_executable(my_program main.cpp)
target_link_libraries(my_program PRIVATE genogrove::genogrove)
```

- **No other settings are necessary.** The target brings the include path, the library, htslib and
  zlib, and it requires C++20, so you set no include directory, no library and no C++ standard.
- **Dependencies.** The package finds zlib and htslib itself (htslib through `pkg-config`). They
  must be installed on the computer that builds your project.
- **Version.** A request with a version accepts **only the same minor version**:
  `find_package(genogrove 0.28 ...)` accepts 0.28.x. A request for an older minor version (`0.27`),
  for the major version only (`0`), or for a range over two minor versions does not accept 0.28.0,
  because a 0.(x+1).0 release can break the API. A request without a version accepts any installed
  version. After a successful call, `genogrove_VERSION` holds the installed version.
- If you installed to your own prefix, tell CMake where it is:
  `cmake -S . -B build -DCMAKE_PREFIX_PATH=<prefix>`.

(`find_package(genogrove)` works with genogrove 0.27.1 and later. Earlier releases installed the
package files under names that CMake does not search for.)

**Option 2: Add as subdirectory**

```cmake
add_subdirectory(external/genogrove)

add_executable(my_program main.cpp)
target_link_libraries(my_program PRIVATE genogrove)
```

**Option 3: Use FetchContent**

```cmake
include(FetchContent)

FetchContent_Declare(
    genogrove
    GIT_REPOSITORY https://github.com/genogrove/genogrove.git
    GIT_TAG v0.28.0  # a release tag; `main` follows the newest changes
)
FetchContent_MakeAvailable(genogrove)

add_executable(my_program main.cpp)
target_link_libraries(my_program PRIVATE genogrove)
```

With options 2 and 3 genogrove is built as a part of your project, and the target is named
`genogrove`. The name `genogrove::genogrove` exists only in the installed package of option 1.

genogrove is a **compiled library**, not header-only: the headers under `include/` are backed by
`libgenogrove` (built from `src/`), which itself links htslib and zlib. The CMake target carries
all of that, so with any of the three options above you only link that one target.

#### Manual Integration

If not using CMake, point the compiler at the headers and link the built library plus its
dependencies:

```bash
# Example with g++ — adjust the two paths to your checkout / build directory
g++ -std=c++20 -I/path/to/genogrove/include main.cpp \
    -L/path/to/genogrove/build -lgenogrove -lhts -lz -lpthread -o my_program
```

- `-lgenogrove` — the library built in step 2 above (`build/libgenogrove.a` or `.so`)
- `-lhts`, `-lz` — htslib and zlib, which genogrove links publicly
- `-lpthread` — on Linux

### Verify Installation

Create a simple test program. It stores one named interval and finds it again with a query:

```cpp
#include <genogrove/structure/grove/grove.hpp>
#include <genogrove/data_type/interval.hpp>
#include <iostream>

namespace gdt = genogrove::data_type;
namespace gst = genogrove::structure;

int main() {
    gst::grove<gdt::interval, std::string> g(100);
    g.insert_data("chr1", gdt::interval{100, 200}, "FOO");

    auto hits = g.intersect(gdt::interval{150, 160}, "chr1");
    std::cout << hits.get_keys().size() << " " << hits.get_keys()[0]->get_data() << "\n";
    return 0;
}
```

Compile and run, using the same include path and libraries as in
[Manual Integration](#manual-integration) (or a small CMake project, see
[CMake Integration](#cmake-integration) for the target name of each method):

```bash
g++ -std=c++20 -I/path/to/genogrove/include test.cpp \
    -L/path/to/genogrove/build -lgenogrove -lhts -lz -lpthread -o test   # drop -lpthread on macOS
./test
# Output: 1 FOO
```

If the compiler reports `genogrove/data_type/interval.hpp: No such file or directory`, the `-I`
path is wrong; if the linker reports undefined references to `genogrove::` symbols, `-L` /
`-lgenogrove` is missing.

### Development Build

For development with debugging symbols and sanitizers:

```bash
cmake -S . -B build-debug \
    -DCMAKE_BUILD_TYPE=Debug \
    -DBUILD_TESTING=ON \
    -DENABLE_SANITIZER=ON
cmake --build build-debug
```

See `SANITIZERS.md` in the repository for more information on using AddressSanitizer and UndefinedBehaviorSanitizer.

The CMake options of the project:

| Option | Default | Effect |
|---|---|---|
| `BUILD_TESTING` | `ON` | build the tests (pass `-DBUILD_TESTING=OFF` to skip them) |
| `BUILD_CLI` | `OFF` | build the `genogrove` command-line program (see {doc}`/cli`) |
| `BUILD_BENCHMARKS` | `OFF` | build the benchmarks |
| `ENABLE_SANITIZER` | `OFF` | build with AddressSanitizer and UndefinedBehaviorSanitizer |
| `GENOGROVE_STRICT_WARNINGS` | `OFF` | build the library, the CLI and the tests with `-Wall -Wextra -Werror` (GCC and Clang; with another compiler CMake prints a warning and the option has no effect) |

`GENOGROVE_STRICT_WARNINGS` is for contributors: the project's CI turns it on, so a new compiler
warning in the headers, the sources or the tests fails CI. Configure with
`-DGENOGROVE_STRICT_WARNINGS=ON` to get the same result on your computer before you open a pull
request. You do not need it to use the library, and a default build gets no extra warning flag.

### Troubleshooting

**htslib not found**

CMake finds htslib through `pkg-config` only, so `pkg-config` must find the file `htslib.pc`.
`htslib.pc` is a text file that htslib installs, usually in `<prefix>/lib/pkgconfig`, where
`<prefix>` is the directory htslib was installed to. If htslib is in a directory that `pkg-config`
does not search, give the directory that holds `htslib.pc`:

```bash
# Check what pkg-config finds: a version number such as 1.21 means htslib is found;
# "Package htslib was not found in the pkg-config search path" means it is not
pkg-config --modversion htslib

# Find the htslib prefix (Homebrew; for another install, search for the file)
brew --prefix htslib
find / -name htslib.pc 2>/dev/null

# Give the directory of htslib.pc
export PKG_CONFIG_PATH=/path/to/htslib/lib/pkgconfig
cmake -S . -B build
```

A project that uses `find_package(genogrove)` looks for htslib through `pkg-config` again, so keep
`PKG_CONFIG_PATH` set when you configure that project too.

**C++20 features not available**

Ensure your compiler supports C++20:

```bash
# Check GCC version
g++ --version  # Should be 13+

# Check Clang version
clang++ --version  # Should be 16+
```

**Build fails on older systems**

Consider using a newer compiler via devtoolset (RHEL/CentOS) or a PPA (Ubuntu):

```bash
# Ubuntu example
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt update
sudo apt install gcc-13 g++-13
export CXX=g++-13
```

### Next Steps

Once installed, proceed to the next sections of the user guide to learn how to use genogrove effectively.

::::

::::{tab-item} {{ py_tab }}
:sync: py

### Install

```bash
pip install pygenogrove
```

Wheels are published for Python 3.10–3.14 (3.9 is end-of-life and no longer built) on Linux x86_64
(glibc, not musl) and Apple Silicon macOS 15+. pygenogrove 0.10.0 is the last release with a macOS 14 wheel; on
macOS 14 run `pip install pygenogrove==0.10.0` or build from source. A wheel bundles the genogrove C++ library and
htslib, so nothing else needs to be installed. On any other platform — Intel Mac, Windows, aarch64
or musl Linux — `pip install pygenogrove` builds from the source distribution, which requires a
C++20 compiler, CMake 3.15+ (the pygenogrove build; the C++ library alone needs 3.14), htslib, and
Python 3.10+; the same applies to building a checkout by hand:

```bash
git clone --recursive https://github.com/genogrove/pygenogrove.git
cd pygenogrove
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

### Verify Installation

```python
import pygenogrove as pg

g = pg.Grove(100)
g.insert("chr1", pg.GenomicCoordinate("+", 100, 200), "FOO")

hits = list(g.intersect(pg.GenomicCoordinate("*", 150, 160), "chr1"))
print(len(hits), hits[0].data)      # 1 FOO
```

### Checking your version

`pygenogrove` exposes two module-level version attributes that move on independent cadences — the binding package versions its own surface, while `__genogrove_version__` advertises the bound C++ library. When filing a bug, report **both**:

```python
import pygenogrove as pg
print(pg.__version__)             # the pygenogrove package version, e.g. "0.10.1"
print(pg.__genogrove_version__)   # the genogrove C++ library it was built against, e.g. "0.27.1"
```

The Python package can contain an older genogrove than the newest C++ release. That is normal: the
Python tabs of this guide describe the pygenogrove version in their label.

::::

:::::