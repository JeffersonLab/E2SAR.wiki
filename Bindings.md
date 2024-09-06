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

### Binding details
We list the C++ `e2sar` classes that are bound to Python and explain how their input, output, and return types are mapped to Python equivalents.

#### Bindings for the C++ `e2sar::EjfatURI` class
The C++ `e2sar::EjfatURI` class is mapped to the Python class `e2sar_py.EjfatURI`, with its public methods detailed in the table below. Their usage is further demonstrated in the Jupyter notebook examples.

<details>
  <summary>Click to expand</summary>
 <table>
    <thead>
      <tr>
        <th>Members</th>
        <th>C++ `e2sar::EjfatURI` class </th>
        <th>Python `e2sar_py.EjfatURI` class <br> </th>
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
        <td>EjfatURI(uri: str, tt: e2sar_py.EjfatURI.TokenType)</td>
        <td>C++ and Python functions use the same default parameter values.</td>
      </tr>
      <tr>
        <td>Get/Set LB name</td>
        <td>const std::string get_lbName();<br>void set_lbName(const std::string &);</td>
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
        <td>Functions return a `result&lt;&lt;std::pai&lt;ip::address, u_int16_t>>` data type: get IP addresses </td>
        <td>result&lt;&lt;std::pai&lt;ip::address, u_int16_t>> get_cpAddr();
        <br>result&lt;&lt;std::pai&lt;ip::address, u_int16_t>> get_dataAddrv4();
        <br>result&lt;&lt;std::pai&lt;ip::address, u_int16_t>> get_dataAddrv6();
        <br>result&lt;&lt;std::pai&lt;ip::address, u_int16_t>> get_syncAddr();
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
        <td>Initialize objects from environment variable. Returns a `result&lt;EjfatURI>` data type </td>
        <td>result&lt;EjfatURI> getFromEnv(const std::string &, TokenType tt, bool);</td>
        <td>EjfatURI.get_from_env(env_var: str, tt: e2sar_py.EjfatURI.TokenType, preferV6: bool) -> E2SARResultEjfatURI </td>
        <td>The Python function returns an `E2SARResultEjfatURI` object, where the `value` attribute is an `EjfatURI` instance. C++ and Python functions use the same default parameter values. </td>
      </tr>
    </tbody>
  </table>
</details>