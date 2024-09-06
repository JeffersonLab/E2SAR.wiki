# Bindings

## Python Bindings
The Python bindings for E2SAR are implemented with [pybind11](https://github.com/pybind/pybind11). You can find the source code in the '[src/pybind](https://github.com/JeffersonLab/E2SAR/tree/main/src/pybind)' directory.

### Usage
The pybind11 module, named `e2sar_py`, is built alongside the C++ library and is named `e2sar_py.cpython-<platform>.so` based on the platform. To use the module, add its path to the Python environment:

```python3
# Add the path of the pybind module
import sys
sys.path.append('/path/to/e2sar_py.cpython-<platform>.so')

# Import the module
import e2sar_py
# Your Python code here
```

### Examples
We provide Jupyter notebooks in the '[scripts/notebooks/pybind11_examples](https://github.com/JeffersonLab/E2SAR/tree/main/scripts/notebooks/pybind11_examples)' directory to demonstrate Python usage.

- [example_DataPlane.ipynb](https://github.com/JeffersonLab/E2SAR/tree/main/scripts/notebooks/pybind11_examples/example_DataPlane.ipynb): Shows how to use the Python `Segmenter` and `Reassembler` classes to send and receive messages without a real FPGA control plane.
- [example_EjfatURI.ipynb](https://github.com/JeffersonLab/E2SAR/tree/main/scripts/notebooks/pybind11_examples/example_EjfatURI.ipynb): Demonstrates how to create Python `EjfatURI` classes and handle cases where C++ functions return `result<T>` types.

### Binding overview

We provide Python bindings for the following C++ classes. To ensure better organization, the compiled Python module `e2sar_py` includes two submodules: `ControlPlane` and `DataPlane`.

| C++ class | Python class |
|----------|----------|
|`boost::asio::ip::address`|`e2sar_py.IPAddress`|
|`e2sar::E2SARErrorc`|`e2sar_py.E2SARErrorc`|
|`e2sar::E2SARErrorInfo`|`e2sar_py.E2SARErrorInfo`|
|`e2sar::REHdr`|`e2sar_py.REHdr`|
|`e2sar::LBHdr`|`e2sar_py.LBHdr`|
|`e2sar::SyncHdr`|`e2sar_py.SyncHdr`|
|`e2sar::EjfatURI`|`e2sar_py.EjfatURI`|
|`e2sar::LBManager`|`e2sar_py.ControlPlane.LBManager`|
|`e2sar::Segmenter`|`e2sar_py.DataPlane.Segmenter`|
|`e2sar::Reassembler`|`e2sar_py.DataPlane.Reassembler`|

### Binding details
We list the C++ `e2sar` classes that are bound to Python and explain how their input, output, and return types are mapped to Python equivalents. Their usage is further demonstrated in the Jupyter notebook examples.

#### Bindings for the C++ `e2sar::EjfatURI` class
The C++ `e2sar::EjfatURI` class is mapped to the Python class `e2sar_py.EjfatURI`, with its public methods detailed in the table below.

<details>
  <summary>Click to expand</summary>
 <table>
    <thead>
      <tr>
        <th>Members</th>
        <th>C++ `e2sar::EjfatURI` class </th>
        <th>Python `e2sar_py.EjfatURI` class</th>
        <th>Notes</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Enum class</td>
        <td>EjfatURI::TokenType::admin;<br>EjfatURI::TokenType::instance;<br>EjfatURI::TokenType::session;</td>
        <td>EjfatURI.TokenType.admin<br>EjfatURI.TokenType.instance<br>EjfatURI.TokenType.session</td>
        <td></td>
      </tr>
      <tr>
        <td>Constructor</td>
        <td>EjfatURI(const std::string &, TokenType, bool);</td>
        <td>EjfatURI(uri: str, tt: e2sar_py.EjfatURI.TokenType, preferV6: bool)</td>
        <td>C++ and Python functions use the same default parameter values.</td>
      </tr>
      <tr>
        <td>Get/Set LB name</td>
        <td>const std::string get_lbName();
        <br>void set_lbName(const std::string &);</td>
        <td>EjfatURI.lb_name</td>
        <td>The C++ get and set methods are mapped to the `lb_name` attribute of type string in the Python `EjfatURI` class.</td>
      </tr>
      <tr>
        <td>Get/Set LB ID </td>
        <td>const std::string get_lbId();<br>void set_lbId(const std::string &);</td>
        <td>EjfatURI.lb_id</td>
        <td>Similar as above.</td>
      </tr>
      <tr>
        <td>Get/Set session ID </td>
        <td>const std::string get_sessionId();<br>void set_sessionId(const std::string &);</td>
        <td>EjfatURI.session_id</td>
        <td>Similar as above.</td>
      </tr>
      <tr>
        <td>Void functions: set tokens </td>
        <td>void set_InstanceToken(const std::string &);
        <br>void set_SessionToken(const std::string &);</td>
        <td>EjfatURI.set_instance_token(token: str) -> None
        <br>EjfatURI.set_session_token(token: str) -> None</td>
        <td></td>
      </tr>
      <tr>
        <td>Void functions: set IP v4/v6 addresses </td>
        <td>void set_syncAddr(const std::pair&lt;ip::address, u_int16_t> &);
        <br>void set_dataAddr(const std::pair&lt;ip::address, u_int16_t> &);</td>
        <td>EjfatURI.set_sync_addr(ip_tuple: Tuple[e2sar_py.IPAddress, int]) -> None
        <br>EjfatURI.set_data_addr(ip_tuple: Tuple[e2sar_py.IPAddress, int]) -> None</td>
        <td>The C++ `std::pair` is mapped to a Python tuple, and the C++ `ip::address` class is mapped to the Python helper class `e2sar_py.IPAddress`. You can create `e2sar_py.IPAddress` Python objects using the method `e2sar_py.IPAddress.from_string(ip_str: str)`.</td>
      </tr>
      <tr>
        <td>Functions return a bool value </td>
        <td>bool get_useTls();
        <br>bool has_dataAddrv4();
        <br>bool has_dataAddrv6();
        <br>bool has_dataAddr();
        <br>bool has_syncAddr();
        </td>
        <td>EjfatURI.get_useTls() -> bool
        <br>EjfatURI.has_data_addr_v4() -> bool
        <br>EjfatURI.has_data_addr_v6() -> bool
        <br>EjfatURI.has_data_addr() -> bool
        <br>EjfatURI.has_sync_addr() -> bool</td>
        <td></td>
      </tr>
      <tr>
        <td>Functions return a `result&lt;std::string>` data type: get tokens </td>
        <td>result&lt;std::string> get_InstanceToken();
        <br>result&lt;std::string> get_SessionToken();
        <br>result&lt;std::string> get_AdminToken();
        </td>
        <td>EjfatURI.get_instance_token() -> e2sar_py.E2SARResultString
        <br>EjfatURI.get_session_token() -> e2sar_py.E2SARResultString
        <br>EjfatURI.get_admin_token() -> e2sar_py.E2SARResultString
        </td>
        <td>The Python functions return an `e2sar_py.E2SARResultString` object `rt_obj`. The actual values can be accessed using `rt_obj.value()`. The error information can be accessed using `rt_obj.value()`.</td>
      </tr>
      <tr>
        <td>Functions return a `result&lt;&lt;std::pair&lt;ip::address, u_int16_t>>` data type: get IP addresses </td>
        <td>result&lt;&lt;std::pair&lt;ip::address, u_int16_t>> get_cpAddr();
        <br>result&lt;&lt;std::pair&lt;ip::address, u_int16_t>> get_dataAddrv4();
        <br>result&lt;&lt;std::pair&lt;ip::address, u_int16_t>> get_dataAddrv6();
        <br>result&lt;&lt;std::pair&lt;ip::address, u_int16_t>> get_syncAddr();
        </td>
        <td>EjfatURI.get_cp_addr() -> e2sar_py.E2SARResultPairIP
        <br>EjfatURI.get_data_addr_v4() -> e2sar_py.E2SARResultPairIP
        <br>EjfatURI.get_data_addr_v6() -> e2sar_py.E2SARResultPairIP
        <br>EjfatURI.get_sync_addr() -> e2sar_py.E2SARResultPairIP
        </td>
        <td>The Python functions return an object whose `value` is a Python tuple, with the first element being an `e2sar_py.IPAddress` instance.</td>
      </tr>
      <tr>
        <td>Get control plane hostname and port </td>
        <td>result&lt;&lt;std::string, u_int16_t>> get_cpHost();</td>
        <td>EjfatURI.get_cp_host() -> e2sar_py.E2SARResultPairString</td>
        <td>The Python functions return an object whose `value` is a Python tuple, with the first element being a Python string.</td>
      </tr>
      <tr>
        <td>Cast the `EjfatURI` object to a string</td>
        <td>std::string to_string(TokenType);</td>
        <td>EjfatURI.to_string() -> str</td>
        <td></td>
      </tr>
      <tr>
        <td>Initialize the `EjfatURI` object from an environment variable. Returns a `result&lt;EjfatURI&gt;` data type.</td>
        <td>result&lt;EjfatURI> getFromEnv(const std::string &, TokenType tt, bool);</td>
        <td>EjfatURI.get_from_env(env_var: str, tt: e2sar_py.EjfatURI.TokenType, preferV6: bool) -> e2sar_py.E2SARResultEjfatURI </td>
        <td>The Python function returns an `E2SARResultEjfatURI` object, where the `value` attribute is an `EjfatURI` instance. C++ and Python functions use the same default parameter values. </td>
      </tr>
    </tbody>
  </table>
</details>

#### Bindings for the C++ `e2sar::LBManager` class
The C++ `e2sar::LBManager` class is mapped to the Python `LBManager` class in the `e2sar_py.ControlPlane` submodule. The details are to be verified and finalized.

#### Bindings for the C++ `e2sar::Segmenter` class
The C++ `e2sar::Segmenter` class is mapped to the Python `Segmenter` class in the `e2sar_py.DataPlane` submodule, with its public methods detailed in the table below.

<details>
  <summary>Click to expand</summary>
 <table>
    <thead>
      <tr>
        <th>Members</th>
        <th>C++ `e2sar::Segmenter` class </th>
        <th>Python `e2sar_py.DataPlane.Segmenter` class</th>
        <th>Notes</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Struct</td>
        <td>Segmenter::SegmenterFlags</td>
        <td>DataPlane.SegmenterFlags</td>
        <td>All members of the C++ struct are bound to Python.The default values are the same.</td>
      </tr>
      <tr>
        <td>Constructor</td>
        <td>Segmenter(const EjfatURI &, u_int16_t, u_int32_t, const SegmenterFlags &);</td>
        <td>Segmenter(uri: e2sar_py.EjfatURI, data_id: int,sflags: e2sar_py.DataPlane.SegmenterFlags)</td>
        <td>C++ and Python functions use the same default parameter values.</td>
      </tr>
      <tr>
        <td>Void function: stop threads</td>
        <td>void stopThreads();</td>
        <td>Segmenter.stopThreads() -> None </td>
        <td></td>
      </tr>
      <tr>
        <td>Functions return an integer</td>
        <td>const u_int16_t getMTU();
        <br>const size_t getMaxPldLen();</td>
        <td>Segmenter.getMTU() -> int
        <br>Segmenter.getMaxPldLen() -> int </td>
        <td></td>
      </tr>
      <tr>
        <td>Functions return a `boost&lt;tuple>` data type</td>
        <td>const boost::tuple&lt;u_int64_t, u_int64_t, int> getSendStats();
        <br>const boost::tuple&lt;u_int64_t, u_int64_t, int> getSyncStats();</td>
        <td>Segmenter.getSendStats() -> Tuple[int, int, int]
        <br>Segmenter.getSyncStats() -> Tuple[int, int, int] </td>
        <td>The C++ `boost::tuple` is mapped to a Python tuple, where the first element is the message/frame counter, the second element is the error counter, and the last element contains the most recent error information. </td>
      </tr>
      <tr>
        <td>Functions return a `result&lt;int>` data type</td>
        <td>result&lt;int> openAndStart();
        <br>result&lt;int> sendEvent(u_int8_t *, size_t, EventNum_t _eventNum, u_int16_t, u_int16_t entropy);
        <br>result&lt;int> addToSendQueue(u_int8_t *, size_t, EventNum_t _eventNum, u_int16_t, u_int16_t entropy, ...);
        <td>
        <br>Segmenter.OpenAndStart() -> e2sar_py.E2SARResultInt
        <br>Segmenter.sendEvent(send_buf: bytes, buf_len: int, _eventNum: int, _dataId: int, entropy: int) -> e2sar_py.E2SARResultInt
        <br>Segmenter.addToSendQueue(send_buf: bytes, buf_len: int, _eventNum: int, _dataId: int, entropy: int) -> e2sar_py.E2SARResultInt </td>
        <td>The `value()` of the returned Python object is an integer, with 0 indicating success. The Python `send_buf` must be of type `bytes`. If sending a string `str_obj`, convert it to bytes using `str_obj.encode('utf-8')`.</td>
      </tr>
    </tbody>
  </table>
</details>

#### Bindings for the C++ `e2sar::Reassembler` class
The C++ `e2sar::Reassembler` class is mapped to the Python `Reassembler` class in the `e2sar_py.DataPlane` submodule, with its public methods detailed in the table below.

<details>
  <summary>Click to expand</summary>
 <table>
    <thead>
      <tr>
        <th>Members</th>
        <th>C++ `e2sar::Reassembler` class </th>
        <th>Python `e2sar_py.DataPlane.Reassembler` class</th>
        <th>Notes</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Struct</td>
        <td>Reassembler::ReassemblerFlags</td>
        <td>DataPlane.ReassemblerFlags</td>
        <td>All members of the C++ struct are bound to Python.The default values are the same.</td>
      </tr>
      <tr>
        <td>Constructor: Initialize with the number of receiving threads.</td>
        <td>Reassembler(const EjfatURI &, size_t, const ReassemblerFlags &);</td>
        <td>Reassembler(uri: e2sar_py.EjfatURI, num_recv_threads: int,rflags: e2sar_py.DataPlane.ReassemblerFlags)</td>
        <td>C++ and Python functions use the same default parameter values.</td>
      </tr>
      <tr>
        <td>Void function: stop threads</td>
        <td>void stopThreads();</td>
        <td>Reassembler.stopThreads() -> None </td>
        <td></td>
      </tr>
      <tr>
        <td>Get the port range: (start_port, end_port)</td>
        <td>const std::pair&lt;int, int>get_recvPorts();</td>
        <td>Reassembler.get_recvPorts() -> Tuple[int, int] </td>
        <td></td>
      </tr>
      <tr>
        <td>Functions return an integer</td>
        <td>const int get_portRange();
        <br>const size_t get_numRecvThreads();</td>
        <td>Reassembler.get_portRange() -> int
        <br>Reassembler.get_numRecvThreads() -> int </td>
        <td></td>
      </tr>
      <tr>
        <td>Function return a `boost&lt;tuple>` data type</td>
        <td>const boost::tuple&lt;EventNum_t, EventNum_t, int lastErrno int grpcErrCnt, int dataErrCnt, E2SARErrorc> getStats();</td>
        <td>Reassembler.getStats() -> Tuple[int, int, int, int, int, e2sar_py.E2SARErrorc] </td>
        <td>The C++ `boost::tuple` is mapped to a Python tuple. The C++ `e2sar::E2SARErrorc` class is mapped to the Python `e2sar_py.E2SARErrorc` class.</td>
      </tr>
      <tr>
        <td>Functions to receive events</td>
        <td>result&lt;int> getEvent(uint8_t **, size_t *, EventNum_t*, uint16_t *);
        <br>result&lt;int> recvEvent(uint8_t **, size_t *, EventNum_t*, uint16_t *);
        <td>
        <br>Reassembler.getEvent(recv_buf: List) -> Tuple[int, int, int, int]
        <br>Reassembler.recvEvent(recv_buf: List) -> Tuple[int, int, int, int] </td>
        <td>The Python `recv_buf` is a mutable object, initialized with `recv_buf=[None]`. The returned Python tuple is structured as (`fail_flag`, `buf_len`, `_eventNum`, `_dataId`) to align with the segmenter parameters. When the function executes successfully, fail_flag will be 0, and `recv_buf` will be populated with the received events.</td>
      </tr>
      <tr>
        <td>Functions return a `result&lt;int>` data type</td>
        <td>result&lt;int> openAndStart();
        <br>result&lt;int> registerWorker(const std::string &, float, float, float);
        <br>result&lt;int> deregisterWorker();
        <td>
        <br>Reassembler.OpenAndStart() -> e2sar_py.E2SARResultInt
        <br>Reassembler.registerWorker(node_name: str, float weight, float min_factor, float max_factor) -> e2sar_py.E2SARResultInt
        <br>Reassembler.deregisterWorker() -> e2sar_py.E2SARResultInt </td>
        <td>The `value()` of the returned Python object is an integer, with 0 indicating success.</td>
      </tr>
    </tbody>
  </table>
</details>
