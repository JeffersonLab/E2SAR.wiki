# Python Bindings
The Python bindings for E2SAR are implemented with [pybind11](https://github.com/pybind/pybind11). You can find the source code in the '[src/pybind](https://github.com/JeffersonLab/E2SAR/tree/main/src/pybind)' directory.

In addition there is a higher level more Pythonic interface that wraps the pybind11 bindings, named `e2sar` python package under [src/python](https://github.com/JeffersonLab/E2SAR/tree/main/src/python). It comes with its own example CLI application under [src/python/e2sar/cli](https://github.com/JeffersonLab/E2SAR/tree/main/src/python/e2sar/cli).

Both packages become available via [Conda](Code-and-Binaries.md) install. 

## Usage

### e2sar_py
The pybind11 module, named `e2sar_py`, is built alongside the C++ library and is named `e2sar_py.cpython-<platform>.so` based on the platform. To use the module, add its path to the Python environment via `sys.path.append()` with Python or `export PYTHONPATH=<path>` with Bash.

```python
# Add the path of the pybind module
import sys
sys.path.append('/path/to/e2sar_py.cpython-<platform>.so')

# Import the module
import e2sar_py
# Your Python code here
```

#### Examples
We provide Jupyter notebooks in the '[scripts/notebooks/pybind11_examples](../scripts/notebooks/pybind11_examples)' directory and the test suites to demonstrate the Python interfaces.

- [example_EjfatURI.ipynb](../scripts/notebooks/pybind11_examples/example_EjfatURI.ipynb): Demonstrates how to create Python `EjfatURI` classes and handle cases where C++ functions return `result<T>` types.
- [test_b2b_DP.py](../test/py_test/test_b2b_DP.py): demonstrate how to use Segmenter and Reassembler back-to-back on the local host.

#### Binding overview

We provide Python bindings for the following C++ classes. To ensure better organization, the compiled Python module `e2sar_py` includes two submodules: `ControlPlane` and `DataPlane`.

| C++ class | Python class |
|----------|----------|
|`boost::asio::ip::address`|`e2sar_py.IPAddress`|
|`e2sar::E2SARErrorc`|`e2sar_py.E2SARErrorc`|
|`e2sar::E2SARErrorInfo`|`e2sar_py.E2SARErrorInfo`|
|`e2sar::REHdr`|`e2sar_py.REHdr`|
|`e2sar::LBHdr`|`e2sar_py.LBHdr`|
|`e2sar::SyncHdr`|`e2sar_py.SyncHdr`|
|`e2sar::e2sar_py.Affinity`|`e2sar_py.Affinity`|
|`e2sar::EjfatURI`|`e2sar_py.EjfatURI`|
|`e2sar::LBManager`|`e2sar_py.ControlPlane.LBManager`|
|`e2sar::Segmenter`|`e2sar_py.DataPlane.Segmenter`|
|`e2sar::Reassembler`|`e2sar_py.DataPlane.Reassembler`|


#### Sending and receiving data with Segmenter and Reassembler
##### Segmenter
The underlying C++ `Segmenter` uses `u_int8_t*` pointers to reference data buffers, a type not directly supported in Python. We utilize the [Python buffer protocol](https://docs.python.org/3.9/c-api/buffer.html) provided by pybind11's [`py::buffer`](https://pybind11.readthedocs.io/en/stable/advanced/pycpp/numpy.html#buffer-protocol) to bridge the gap.

When sending data from Python, wrap your data in a buffer-compatible type. Here are two common approaches:

- Using Python's built-in buffer-compatible types:

  Suitable built-in types include `bytes`, `bytearray`, and `memoryview`. You can use the following helper function to check if your object supports the buffer protocol:

  ```python
  def supports_buffer_protocol(obj):
      try:
          memoryview(obj)
          return True
      except TypeError:
          return False

  # Examples:
  print(supports_buffer_protocol(b'abc'))                   # True
  print(supports_buffer_protocol(bytearray(b'abc')))        # True
  print(supports_buffer_protocol(memoryview(b'abc')))       # True
  print(supports_buffer_protocol([1,2,3]))                  # False
  print(supports_buffer_protocol("Hello"))                  # False
  ```

- Using NumPy arrays:

  NumPy arrays naturally support the buffer protocol and can represent multi-dimensional data efficiently. When using NumPy arrays, ensure we explicitly inform the Segmenter of the total data length (in bytes) being sent.

##### Reassmbler

The C++ `Reassembler::getEvent` and `Reassembler::recvEvent` methods retrieve event data as raw pointers (`uint8_t **`). We wrap the raw pointer to Python bytes objects or numpy arrays.

Below are the Python binding signatures for `Reassembler::getEvent`. Both signatures refer to the same underlying C++ method. By default, the method returns data as Python bytes. However, if the context is known to be a numPy array and the data type is specified, you can use the numPy interface, which provides elements structured according to their data types.

An identical set of signatures also applies to `Reassembler::recvEvent`.

- Get data as Python bytes:

  ```python
  def getEventBytes() -> Tuple[int, bytes, int, int]:
      """
      Retrieves event data along with metadata.

      Returns:
          Tuple[int, bytes, int, int]:
              - Received length in bytes (int).
                - Returns -2 if an error occurs during retrieval.
                - Returns -1 if the buffer is empty (no message received).
              - Event data (bytes).
              - Event number (int).
              - Data identifier (int).
      """
      pass
  ```
- Get data as a 1D NumPy array:
  ```python
  def get1DNumpyArray(data_type: np.dtype) -> Tuple[int, np.ndarray, int, int]:
      """
      Retrieves an event from the Reassembler EventQueue as a 1D NumPy array.

      Args:
          data_type (np.dtype): Desired data type for the returned NumPy array.

      Returns:
          Tuple[int, np.ndarray, int, int]:
              - Event length in bytes (int), or negative error code.
              - Event data as a NumPy array (np.ndarray).
              - Event number (int).
              - Data identifier (int).
      """
      pass
  ```

#### Binding details
We bind the C++ functions to Python according to their return types. Our goal is to ensure that most of the C++ public methods and structs are covered, and that the return types in Python match their corresponding C++ return types. For more details, please refer to the [pybind11 built-in type conversion guide](https://pybind11.readthedocs.io/en/stable/advanced/cast/overview).

However, there are a few specific exceptions:
- C++ functions returning `result<boost::tuple> `are directly converted to Python tuples.
- Methods like `Reassembler::recvEvent` and `Reassembler::getEvent` also return Python tuples directly.
- [ ] The asynchronous method `Segmenter::addToSendQueue` with callback.

To quickly inspect available methods and their signatures in Python, use:

```python
dir(py_class)            # List available methods and attributes
help(py_class.function)  # Show detailed function signature and documentation
```

#### Support for the C++ `Result<T>` type
We bind the C++ `result<T>` type to different Python `e2sar_py.E2SARResultxxx` objects. Check [py_e2sar.cpp](../src/pybind/py_e2sar.cpp) for details. When retrieving the returned context from a underlying C++ `result<T>` function, follow this convention:

```python
res = some_function()  # an e2sar_py.E2SARResultXXXX instance
if res.has_error():
  print(res.error())   # check the error message

ret = res.value()   # the context
```

#### Testing with `pytest`
We use pytest to test the Python functionality. Currently, we support two test suites:

- **unit**: Tests individual functions and methods at small scope.
- **b2b**: Tests the local back-to-back Segmenter & Reassembler without involving any mock or real Load Balancer (LB). It includes send-and-receive tests using strings and numpy arrays.
- [ ] **cp**: Tests the Control Pplane functions against a real LB.
- [ ] **lb-b2b**: Tests with a real LB in-the-loop on localhost.

We recommend launching the `b2b` test suites separately as it requires a certain amount of memory. Running it alongside other tests may cause resource contention or failures.

### e2sar

EJ-FAT proxy with a pythonic interface. Provides `send()`/`recv()` over EJFAT's segmentation and reassembly dataplane using the [E2SAR](https://github.com/JeffersonLab/E2SAR) library.

#### Installation

Requires [pixi](https://pixi.sh) for environment management.

```bash
# Verify pye2sar is available
pixi run python -c "import e2sar; print(p2sar.get_version())"
```

#### Usage Example

```python
import e2sar

URI_SEG = "ejfat://token@lb-host:9876/lb/1?sync=sync-host:12345&data=127.0.0.1:10000"
URI_REAS = "ejfat://token@lb-host:9876/lb/1?sync=sync-host:12345&data=127.0.0.1"

def main():
    ctx = pye2sar.Context()

    # Create a PUSH socket (sender/segmenter)
    push = ctx.push(URI_SEG, data_id=0x0505, event_src_id=0x11223344)

    # Create a PULL socket (receiver/reassembler)
    pull = ctx.pull(URI_REAS, data_ip="127.0.0.1", data_port=10000)

    # Send a message
    push.send(b"hello EJFAT")

    # Receive it
    msg = None
    while msg is None:
        msg = pull.recv()

    print(f"Received: {msg}")

    push.close()
    pull.close()

main()
```

Both classes support context managers:

```python
with ctx.push(URI_SEG) as push:
    push.send(b"managed send")
```

#### Testing

```bash
# Run all tests
pixi run -e test test

# Or directly
pixi run -e test pytest tests/ -v
```

The test suite includes:
- Basic send/recv on localhost
- Error handling (bad URIs, use after close)
- Context manager lifecycle
- Asymmetric load tests (skipped in-process; see CLI below)

##### CLI Send/Recv (for multi-process testing)

Due to e2sar's internal threading model, bulk send+recv must run in
separate processes. Use terminal job control:

```bash
# Terminal 1: start receiver first
pixi run recv -n 3000 -t 10

# Terminal 2: start sender
pixi run send -n 3000 -s 1048576
```

Full options:

```bash
pixi run send --help
pixi run recv --help
```

Example with rate limiting (sender 10x faster than receiver):

```bash
# Receiver with artificial delay
pixi run recv -n 1000 --delay 0.01 -t 15

# Sender at full speed
pixi run send -n 1000 -s 1024
```

#### Configuration Options

##### Segmenter (PUSH)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `uri` | str | required | EJFAT URI with `data=<ip>:<port>` specifying destination |
| `data_id` | int | `0x0505` | ID of originating segmentation point (carried in RE header) |
| `event_src_id` | int | `0x11223344` | ID of sending host (carried in Sync header) |
| `mtu` | int | `1500` | MTU for segmentation; events > (mtu-64) bytes get fragmented. 0=auto |
| `rate_gbps` | float | `-1.0` | Send rate cap in Gbps. Negative = unlimited |
| `num_send_sockets` | int | `4` | Number of source ports (helps LAG distribution to FPGA) |
| `snd_socket_buf_size` | int | `3145728` | SO_SNDBUF (requires `net.core.wmem_max` >= this) |
| `use_cp` | bool | `False` | Enable control plane sync messages. True with a real LB |

##### Segmenter - Advanced

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `sync_period_ms` | int | `1000` | Period (ms) between sync messages to control plane |
| `sync_periods` | int | `2` | Number of sync periods for averaging reported send rate |
| `dpv6` | bool | `False` | Use IPv6 dataplane |
| `connected_socket` | bool | `True` | Use connected UDP sockets |

##### Reassembler (PULL)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `uri` | str | required | EJFAT URI |
| `data_ip` | str | "" (inferred) | IP address to listen on |
| `data_port` | int | `10000` | Starting UDP port |
| `num_recv_threads` | int | `1` | Number of receive threads (each gets assigned ports) |
| `use_cp` | bool | `False` | Enable control plane (register worker, send state) |
| `with_lb_header` | bool | `True` | Expect LB header on packets. True for direct testing, False behind real LB |
| `event_timeout_ms` | int | `500` | Max ms to wait for all fragments before declaring event lost |
| `rcv_socket_buf_size` | int | `3145728` | SO_RCVBUF (requires `net.core.rmem_max` >= this) |

##### Reassembler - Advanced

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `port_range` | int | `-1` | Override: 2^portRange ports opened. -1 = auto from thread count |
| `validate_cert` | bool | `True` | Validate TLS certificate on control plane connection |
| `period_ms` | int | `100` | SendState gRPC period in ms (only relevant with CP) |
| `weight` | float | `1.0` | Processing power weight for LB slot allocation |
| `min_factor` | float | `0.5` | Min slots = (total/nodes) * min_factor |
| `max_factor` | float | `2.0` | Max slots = (total/nodes) * max_factor. 0 = no max |
| `epoch_ms` | int | `1000` | Epoch length in ms for PID controller |
| `Ki` | float | `0.0` | PID integral gain |
| `Kp` | float | `0.0` | PID proportional gain |
| `Kd` | float | `0.0` | PID derivative gain |
| `set_point` | float | `0.0` | PID set point (queue occupancy fraction) |

#### Notes

##### Memory and Safety

**Send path (`sendEvent`):** The pybind11 binding uses the Python buffer protocol. The C++ side reads from the buffer synchronously during the call. The Python `bytes` object is held alive by the caller.
Safe - no dangling references.

**Receive path (`recvEventBytes`):** The C++ `getEvent`/`recvEvent` allocates `new uint8_t[bufferLength]` per event. The pybind11 wrapper copies this into a `py::bytes` object and frees the C++ buffer. The returned Python `bytes` is an independent copy with its own reference count. Safe - no shared mutable state.

**Single-producer constraint:** Do not call `send()` concurrently from multiple coroutines on the same Segmenter instance. The internal event numbering is not thread-safe from the Python side. Use one sender coroutine per Segmenter. Multiple Segmenter instances are fine.

**Single-consumer constraint:** Similarly, do not call `recv()` concurrently from multiple coroutines on the same Reassembler. The underlying queue dequeue is safe, but the pybind11 wrapper returns ownership of a single buffer per call.

**Cleanup:** Always call `close()` or use `with` to ensure C++ threads are joined. The `__del__` fallback handles forgotten closes, but destructor timing in Python is not guaranteed.

