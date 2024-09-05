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

#### Bindings for `e2sar::EjfatURI`
The C++ `e2sar::EjfatURI` class is mapped to the Python class `e2sar_py.EjfatURI` with its public methods listed in the table below.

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
        <td>EjfatURI::TokenType::admin<br>EjfatURI::TokenType::instance<br>EjfatURI::TokenType::session</td>
        <td>e2sar_py.EjfatURI.TokenType.admin<br>e2sar_py.EjfatURI.TokenType.instance<br>e2sar_py.EjfatURI.TokenType.session</td>
        <td></td>
      </tr>
      <tr>
        <td>Constructor</td>
        <td>EjfatURI(const std::string &, TokenType, bool)`</td>
        <td>e2sar_py.EjfatURI(uri:str, tt:e2sar_py.EjfatURI.TokenType)</td>
        <td>The same default parameters.</td>
      </tr>
      <tr>
        <td>Get/Set LB name</td>
        <td>const std::string get_lbName()<br>void set_lbName(const std::string &)const std::string get_lbName()</td>
        <td>e2sar_py.EjfatURI.lb_name</td>
        <td>The C++ get and set methods are mapped to the `lb_name` attribute of type string in the Python `EjfatURI` class.</td>
      </tr>
      <tr>
        <td>Get/Set LB ID </td>
        <td>const std::string get_lbId()<br>void set_lbId(const std::string &)</td>
        <td>e2sar_py.EjfatURI.lb_id</td>
        <td></td>
      </tr>
      <tr>
        <td>Get/Set session ID </td>
        <td>const std::string get_sessionId()<br>void set_sessionId(const std::string &)</td>
        <td>e2sar_py.EjfatURI.session_id</td>
        <td></td>
      </tr>
    </tbody>
  </table>
</details>