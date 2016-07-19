Welcome to the go-nvml wiki!

Example program that works:

```go
package main

import "fmt"
import nvml "github.com/davidr/go-nvml"

func main() {
    nvml.NVMLInit()
    devices, _ := nvml.GetAllGPUs()
    fmt.Println("Device count: ", len(devices))
    for _, device := range devices {
        fmt.Println("Device: ",device)
            temp, _ := device.Temp()
            fmt.Println("Temp: ",temp,"C")
        }
    }
```