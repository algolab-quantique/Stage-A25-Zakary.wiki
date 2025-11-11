The project interfaces between Python and C++ in this general way:
```mermaid
graph TB
    subgraph "Python Layer"
        A[Python User Code]
        B[NumPy Arrays]
        C[Python API]
    end
    
    subgraph "Binding Layer"
        D[pybind11 Bindings<br/>*_bindings.cpp]
        E[Type Conversion<br/>py::array ↔ C++]
        F[Function Exposure<br/>PYBIND11_MODULE]
    end
    
    subgraph "C++ Core Layer"
        G[Header Files<br/>*.hpp]
        H[Function Operations]
        I[OpenMP Threading]
        J[GIL Management]
    end
    
    subgraph "Build System"
        K[CMakeLists.txt]
        L[Compiler<br/>clang/gcc]
        M[Dynamic Libraries<br/>.so/.dylib/.dll]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    G --> J
    
    K --> L
    L --> M
    M --> D
```