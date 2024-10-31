# Guide: Setting Up Python 3.13 with Free Threading on Ubuntu 24.04.1 LTS

This guide will walk you through the steps to install Python 3.13 with experimental free threading (GIL disabled) on Ubuntu 24.04.1 LTS. You'll learn how to compile Python from source, set up a virtual environment, and run test programs to compare the performance of free threading and multiprocessing.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Update and Install Dependencies](#1-update-and-install-dependencies)
3. [Download and Compile Python 3.13 Experimental](#2-download-and-compile-python-313-experimental)
   - 2.1 [Compile Standard Python 3.13](#21-compile-standard-python-313)
   - 2.2 [Compile Python 3.13 with Free Threading](#22-compile-python-313-with-free-threading)
4. [Configure the Virtual Environment](#3-configure-the-virtual-environment)
5. [Test Codes](#4-test-codes)
   - 4.1 [Test Code 1: Basic Performance Test](#41-test-code-1-basic-performance-test)
   - 4.2 [Test Code 2: Intensive Performance Test](#42-test-code-2-intensive-performance-test)
6. [Running the Tests](#5-running-the-tests)
7. [Conclusion](#6-conclusion)
8. [Additional Resources](#7-additional-resources)

---

## Prerequisites

- **Ubuntu 24.04.1 LTS** installed
- Basic knowledge of command-line operations
- Internet access for downloading packages

---

## 1. Update and Install Dependencies

First, update your package lists and install the necessary packages for building Python from source.

```bash
sudo apt update
sudo apt install -y build-essential wget libssl-dev zlib1g-dev \
libncurses5-dev libncursesw5-dev libreadline-dev libsqlite3-dev \
libgdbm-dev libdb5.3-dev libbz2-dev libexpat1-dev liblzma-dev \
tk-dev libffi-dev liblzma-dev libgmp-dev
```

---

## 2. Download and Compile Python 3.13 Experimental

Since Python 3.13 is newly released and includes experimental features like free threading, we'll compile it from source.

### 2.1 Compile Standard Python 3.13

We'll first compile the standard version of Python 3.13 to ensure we have a baseline installation.

#### Step 1: Download Python 3.13 Source Code

```bash
cd /usr/src
sudo wget https://www.python.org/ftp/python/3.13.0/Python-3.13.0.tgz
sudo tar xzf Python-3.13.0.tgz
```

#### Step 2: Compile and Install Python 3.13

```bash
cd Python-3.13.0
sudo ./configure --enable-optimizations --with-lto --prefix=/opt/python3.13
sudo make -j$(nproc)
sudo make altinstall
```

**Note:** We use `make altinstall` to avoid overwriting the default `python3` binary.

#### Step 3: Verify the Installation

```bash
/opt/python3.13/bin/python3.13 --version
```

You should see:

```
Python 3.13.0
```

### 2.2 Compile Python 3.13 with Free Threading

Now, we'll compile Python 3.13 with the Global Interpreter Lock (GIL) disabled.

#### Step 1: Clean Previous Builds

Make sure you're in the Python source directory:

```bash
cd /usr/src/Python-3.13.0
sudo make clean
```

#### Step 2: Configure and Compile with GIL Disabled

```bash
sudo ./configure --enable-optimizations --with-lto --prefix=/opt/python3.13-free-threading --disable-gil
sudo make -j$(nproc)
sudo make altinstall
```

**Note:** Compiling with `--disable-gil` enables free threading. This process may take some time.

#### Step 3: Verify the Free Threading Installation

```bash
/opt/python3.13-free-threading/bin/python3.13 --version
```

You should see:

```
Python 3.13.0 (experimental free-threading build)
```

---

## 3. Configure the Virtual Environment

We'll set up virtual environments to use both the standard and free-threaded versions of Python 3.13.

### Step 1: Create a Directory for Virtual Environments

```bash
mkdir ~/python3.13-envs
cd ~/python3.13-envs
```

### Step 2: Create a Virtual Environment with Free Threading

```bash
/opt/python3.13-free-threading/bin/python3.13 -m venv free_threading_env
```

### Step 3: Activate the Virtual Environment

```bash
source free_threading_env/bin/activate
```

Your command prompt should now include `(free_threading_env)`.

### Step 4: Verify the Python Version and GIL Status

```bash
python -VV
```

You should see something like:

```
Python 3.13.0 (main, Oct 31 2024, 21:24:36) [GCC 13.2.0] (experimental free-threading build)
```

Check if the GIL is disabled:

```python
python -c "import sys; print('GIL enabled:', sys._is_gil_enabled())"
```

Expected output:

```
GIL enabled: False
```

---

## 4. Test Codes

We'll create two test programs to compare the performance of single-threading, multithreading, and multiprocessing.

### 4.1 Test Code 1: Basic Performance Test

#### Create the Test File

```bash
nano performance_test.py
```

#### Add the Following Code

```python
import time
import threading
import multiprocessing

def cpu_bound_task(n):
    count = 0
    for i in range(n):
        count += i * i

def run_in_threads(num_threads, n):
    threads = []
    for _ in range(num_threads):
        t = threading.Thread(target=cpu_bound_task, args=(n,))
        threads.append(t)
        t.start()
    for t in threads:
        t.join()

def run_in_processes(num_processes, n):
    processes = []
    for _ in range(num_processes):
        p = multiprocessing.Process(target=cpu_bound_task, args=(n,))
        processes.append(p)
        p.start()
    for p in processes:
        p.join()

if __name__ == "__main__":
    N = 10**7
    NUM_WORKERS = 4

    print("Starting Single Thread Test...")
    start = time.time()
    cpu_bound_task(N)
    end = time.time()
    print(f"Single Thread Duration: {end - start:.2f} seconds\n")

    print("Starting Multithreading Test...")
    start = time.time()
    run_in_threads(NUM_WORKERS, N)
    end = time.time()
    print(f"Multithreading Duration: {end - start:.2f} seconds\n")

    print("Starting Multiprocessing Test...")
    start = time.time()
    run_in_processes(NUM_WORKERS, N)
    end = time.time()
    print(f"Multiprocessing Duration: {end - start:.2f} seconds")
```

Save and close the file (`Ctrl+O`, `Enter`, `Ctrl+X`).

### 4.2 Test Code 2: Intensive Performance Test

#### Create the Test File

```bash
nano intensive_performance_test.py
```

#### Add the Following Code

```python
import time
import threading
import multiprocessing
import sys
import math

def cpu_bound_task(start, end, results, index):
    total = 0
    for i in range(start, end):
        total += math.sqrt(i**3 + i**2 + i)
    results[index] = total

def run_in_threads(num_threads, n):
    threads = []
    results = [0] * num_threads
    chunk_size = n // num_threads
    start_time = time.time()
    for i in range(num_threads):
        start_index = i * chunk_size
        end_index = n if i == num_threads - 1 else (i + 1) * chunk_size
        t = threading.Thread(target=cpu_bound_task, args=(start_index, end_index, results, i))
        threads.append(t)
        t.start()
    for t in threads:
        t.join()
    end_time = time.time()
    total = sum(results)
    return end_time - start_time

def run_in_processes(num_processes, n):
    processes = []
    manager = multiprocessing.Manager()
    results = manager.list([0] * num_processes)
    chunk_size = n // num_processes
    start_time = time.time()
    for i in range(num_processes):
        start_index = i * chunk_size
        end_index = n if i == num_processes - 1 else (i + 1) * chunk_size
        p = multiprocessing.Process(target=cpu_bound_task, args=(start_index, end_index, results, i))
        processes.append(p)
        p.start()
    for p in processes:
        p.join()
    end_time = time.time()
    total = sum(results)
    return end_time - start_time

def single_thread_test(n):
    start_time = time.time()
    total = 0
    for i in range(0, n):
        total += math.sqrt(i**3 + i**2 + i)
    end_time = time.time()
    return end_time - start_time

if __name__ == "__main__":
    N = 5 * 10**7  # Increased workload for intensive computation
    NUM_WORKERS = multiprocessing.cpu_count()  # Number of CPU cores

    print("Python Version:", sys.version)
    print("GIL enabled:", sys._is_gil_enabled())

    print("\nStarting Single Thread Test...")
    single_thread_duration = single_thread_test(N)
    print(f"Single Thread Duration: {single_thread_duration:.2f} seconds\n")

    print(f"Starting Multithreading Test with {NUM_WORKERS} Threads...")
    duration_threads = run_in_threads(NUM_WORKERS, N)
    print(f"Multithreading Duration: {duration_threads:.2f} seconds\n")

    print(f"Starting Multiprocessing Test with {NUM_WORKERS} Processes...")
    duration_processes = run_in_processes(NUM_WORKERS, N)
    print(f"Multiprocessing Duration: {duration_processes:.2f} seconds")
```

Save and close the file.

---

## 5. Running the Tests

### Step 1: Ensure the Virtual Environment is Active

If not already active, activate the virtual environment:

```bash
source free_threading_env/bin/activate
```

### Step 2: Run Test Code 1

Run the basic performance test:

```bash
python -X gil=0 performance_test.py
```

**Note:** The `-X gil=0` flag ensures the GIL is disabled during execution.

### Step 3: Run Test Code 2

Run the intensive performance test:

```bash
python -X gil=0 intensive_performance_test.py
```

### Step 4: Observe the Results

You should see output similar to:

```
Python Version: 3.13.0 experimental free-threading build (main, Oct 31 2024, 21:51:25) [GCC 13.2.0]
GIL enabled: False

Starting Single Thread Test...
Single Thread Duration: 26.45 seconds

Starting Multithreading Test with 8 Threads...
Multithreading Duration: 3.34 seconds

Starting Multiprocessing Test with 8 Processes...
Multiprocessing Duration: 3.43 seconds
```

**Interpretation:**

- **Single Thread:** Takes the longest time as only one CPU core is utilized.
- **Multithreading:** Significantly faster due to parallel execution on multiple cores, enabled by free threading.
- **Multiprocessing:** Similar performance to multithreading, but with additional overhead of process creation.

---

## 6. Conclusion

You have successfully set up Python 3.13 with free threading on your Ubuntu system and executed test programs to compare the performance of single-threading, multithreading, and multiprocessing. The results demonstrate the potential benefits of disabling the GIL in Python for CPU-bound tasks.

---

## 7. Additional Resources

- [Python Official Website](https://www.python.org/)
- [What's New in Python 3.13](https://docs.python.org/3.13/whatsnew/3.13.html)
- [PEP 703 – Making the Global Interpreter Lock Optional in CPython](https://peps.python.org/pep-0703/)
- [Multiprocessing vs. Threading in Python](https://docs.python.org/3/library/multiprocessing.html)

---

**Note:** Free threading in Python 3.13 is an experimental feature. Use it cautiously in production environments, and stay updated with the latest developments from the Python community.