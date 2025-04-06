
# `go-modbus`

Fault-tolerant, fail-fast implementation of the Modbus protocol in Go.

## Introduction

The `go-modbus` library provides a robust and efficient way to implement the Modbus protocol in the Go programming language. It aims to simplify communication with Modbus devices such as PLCs, sensors, and actuators, supporting various Modbus function codes and transmission mediums.

## Key Features

* **Fault Tolerance:** The library is designed to handle common Modbus errors and exceptions, ensuring reliable communication.
* **Fail-Fast:** In case of non-recoverable errors, the library fails quickly, preventing application hang-ups or undefined behavior.
* **Complete Modbus Support:** It implements a wide range of Modbus function codes, allowing for reading and writing both bit and 16-bit data.
* **Multiple Transmission Formats:** Supports communication over TCP and serial lines (RTU and ASCII), enabling integration with diverse Modbus devices.
* **Easy-to-Use API:** The library offers an intuitive API, making it straightforward for developers to send Modbus requests and handle responses.

## Supported Functions

The library supports the following Modbus function codes:

### Bit Access:

* **Read Discrete Inputs (0x02):** Reads the status of discrete inputs from a slave.
* **Read Coils (0x01):** Reads the status of coils from a slave.
* **Write Single Coil (0x05):** Writes a single coil to a slave.
* **Write Multiple Coils (0x0F):** Writes multiple coils to a slave.

### 16-bit Access:

* **Read Input Registers (0x04):** Reads the values of input registers from a slave.
* **Read Holding Registers (0x03):** Reads the values of holding registers from a slave.
* **Write Single Register (0x06):** Writes a single register to a slave.
* **Write Multiple Registers (0x10):** Writes multiple registers to a slave.
* **Read/Write Multiple Registers (0x17):** Performs an atomic read and write operation.
* **Mask Write Register (0x16):** Modifies the bits of a holding register using a mask.
* **Read FIFO Queue (0x18):** Reads a FIFO queue from a slave.

## Supported Formats

The library supports the following Modbus transmission formats:

* **TCP:** For communication over TCP/IP networks.
* **Serial (RTU, ASCII):** For communication over serial lines such as RS-232 or RS-485. RTU is a compact binary format, while ASCII is a human-readable format.

## Usage

### Establishing a Connection

Before using the library, you need to establish a connection with the Modbus device. A connection handler encapsulates the connection details and protocol-specific behavior.

**Modbus TCP**

To connect to a Modbus device over TCP, use the `modbus.NewTCPClientHandler` function:

```go
handler := modbus.NewTCPClientHandler("localhost:502")
handler.Timeout = 10 \* time.Second // Set the timeout
handler.SlaveId = 0x01          // Set the slave ID

err := handler.Connect()
if err != nil {
    log.Fatal(err)
}
defer handler.Close()
```

**Modbus RTU/ASCII**

To connect to a Modbus device over a serial port, use the `modbus.NewRTUClientHandler` or `modbus.NewASCIIClientHandler` function:

```go
handler := modbus.NewRTUClientHandler("/dev/ttyS0") // Or NewASCIIClientHandler
handler.BaudRate = 9600
handler.DataBits = 8
handler.Parity = "N"
handler.StopBits = 1
handler.SlaveId = 0x01
handler.Timeout = 5 \* time.Second

err := handler.Connect()
if err != nil {
    log.Fatal(err)
}
defer handler.Close()
```

### Performing Modbus Requests

Once a connection is established, you can use the `modbus.Client` type to send Modbus requests.

```go
client := modbus.NewClient(handler)

// Read holding registers
results, err := client.ReadHoldingRegisters(100, 10)
if err != nil {
    log.Fatal(err)
}
fmt.Println(results)

// Write a single register
_, err = client.WriteSingleRegister(200, 0x1234)
if err != nil {
    log.Fatal(err)
}
```

### Examples

The following examples demonstrate how to use the `go-modbus` library to perform common Modbus operations.

### Basic Usage:

```go
// Modbus TCP
client := modbus.TCPClient("localhost:502")
// Read input register 9
results, err := client.ReadInputRegisters(8, 1)

// Modbus RTU/ASCII
// Default configuration is 19200, 8, 1, even
client = modbus.RTUClient("/dev/ttyS0")
results, err = client.ReadCoils(2, 1)
```

### Advanced Usage:

Example 1: Modbus TCP

```go
// Modbus TCP
handler := modbus.NewTCPClientHandler("localhost:502")
handler.Timeout = 10 \* time.Second
handler.SlaveId = 0xFF
handler.Logger = log.New(os.Stdout, "test: ", log.LstdFlags)
// Connect manually to handle multiple requests in one connection session
err := handler.Connect()
defer handler.Close()

client := modbus.NewClient(handler)
results, err := client.ReadDiscreteInputs(15, 2)
results, err = client.WriteMultipleRegisters(1, 2, \[\]byte{0, 3, 0, 4})
results, err = client.WriteMultipleCoils(5, 10, \[\]byte{4, 3})
```

Example 2: Modbus RTU/ASCII

```go
// Modbus RTU/ASCII
handler := modbus.NewRTUClientHandler("/dev/ttyUSB0")
handler.BaudRate = 115200
handler.DataBits = 8
handler.Parity = "N"
handler.StopBits = 1
handler.SlaveId = 1
handler.Timeout = 5 \* time.Second

err := handler.Connect()
defer handler.Close()

client := modbus.NewClient(handler)
results, err := client.ReadDiscreteInputs(15, 2)
```

### Reading by Group

This feature allows you to efficiently read multiple registers by grouping consecutive register addresses into a single request. This can significantly reduce overhead and improve performance.

```go
func Test_GroupDeviceRegister(t \*testing.T) {
    input := \[\]DeviceRegister{
        {Tag: "F", Alias: "A6", SlaverId: 1, Function: 3, Address: 1, Quantity: 1},
        {Tag: "A", Alias: "A1", SlaverId: 1, Function: 3, Address: 2, Quantity: 1},
        {Tag: "B", Alias: "A2", SlaverId: 1, Function: 3, Address: 4, Quantity: 1},
        {Tag: "C", Alias: "A3", SlaverId: 1, Function: 3, Address: 5, Quantity: 1},
        {Tag: "D", Alias: "A4", SlaverId: 1, Function: 3, Address: 8, Quantity: 1},
        {Tag: "E", Alias: "A5", SlaverId: 1, Function: 3, Address: 9, Quantity: 1},
        {Tag: "G", Alias: "A7", SlaverId: 1, Function: 3, Address: 10, Quantity: 1},
    }

    {
        grouped := GroupDeviceRegister(input)
        jsonData, err := json.MarshalIndent(grouped, "", "  ")
        if err != nil {
            t.Fatalf("error marshalling result: %v", err)
        }
        t.Logf("Grouped: %s", string(jsonData))
    }
    handler := NewRTUClientHandler("COM3")
    handler.BaudRate = 9600
    handler.DataBits = 8
    handler.Parity = "N"
    handler.StopBits = 1
    handler.SlaveId = 1
    handler.Logger = NewSimpleLogger(os.Stdout, LevelDebug)

    err := handler.Connect()
    if err != nil {
        t.Fatal(err)
    }
    defer handler.Close()
    client := NewClient(handler)
    defer client.GetTransporter().Close()
    result := client.ReadGroupedRegisterValue(input)
    for i, group := range result {
        for j, reg := range group {
            t.Logf("======= group->%v  reg=%v  Address= %v  Tag= %v", i, j, reg.Address, reg.Tag)
        }
    }
}
```

## Error Handling

The `go-modbus` library indicates errors by returning values of the `error` type. You should always check these errors to ensure your application can handle Modbus communication issues correctly.

```go
results, err := client.ReadHoldingRegisters(100, 10)
if err != nil {
    fmt.Println("Error reading registers:", err)
    // Take appropriate action, such as retrying the request or displaying an error message to the user.
}
```

## Logging

The library can log debugging information using the standard Go `log` package. You can enable logging by setting the `Logger` field in the handler.

```go
handler := modbus.NewTCPClientHandler("localhost:502")
handler.Logger = log.New(os.Stdout, "modbus: ", log.LstdFlags)
```

## References

* [Modbus Specifications and Implementation Guides](http://www.modbus.org/specs.php)

## Conclusion

The `go-modbus` library provides a reliable and efficient solution for implementing the Modbus protocol in Go applications. Its fault-tolerance, comprehensive feature support, and straightforward API make it an excellent choice for communicating with a wide range of Modbus devices.
