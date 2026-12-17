# Hybrid Inventory Manager

[![Live Web Simulator](https://img.shields.io/badge/Live-Web_Demo-10b981?style=for-the-badge)](https://mubin-portfolio-web.web.app/demos/hybrid-inventory/)
[![Download Latest Version](https://img.shields.io/badge/Download-Application-success?style=for-the-badge&logo=windows)](https://raw.githubusercontent.com/mubinjahagirdar/Hybrid-Inventory-manager/main/Downloads/HybridInventoryManager.zip)

A capstone project demonstrating a hybrid application using C for binary file storage and C++ for the presentation layer.

## Live Browser Demo
Try the interactive browser simulation mirroring `inventory.c` 56-byte binary `Item` records and `InventoryManager.cpp` validation live at:
- **Live Demo:** https://mubin-portfolio-web.web.app/demos/hybrid-inventory/

## Build and Run Steps

### Using CMake
1. Open a terminal in the root directory.
2. Run `cmake -B build` to generate the build files.
3. Run `cmake --build build` to compile the project.
4. Run the executable:
   - On Windows: `.\build\Debug\HybridInventoryManager.exe` (or `.\build\HybridInventoryManager.exe` depending on the generator).
   - On Linux/Mac: `./build/HybridInventoryManager`

### Using G++ directly (Standalone static Windows binary recommended)
To build a standalone `.exe` that does not require `libstdc++-6.dll` or `libgcc_s_seh-1.dll` at runtime on other Windows machines:
```bash
g++ -static -static-libgcc -static-libstdc++ -Iinclude src/main.cpp src/InventoryManager.cpp src/inventory.c -o HybridInventoryManager
.\HybridInventoryManager
```

## Test Cases
- **Add Items:** Added 3 items (Apples, Bananas, Oranges). Restarted the application and selected "List all", verifying that all 3 items persisted.
- **Update Item:** Selected an item (e.g., Apples) and updated its price. Restarted the application and verified the price remained updated.
- **Delete Item:** Deleted an item (e.g., Bananas). It successfully disappeared from "List all" and could no longer be viewed by ID.
- **Duplicate IDs:** Attempted to add another item with the same ID as an existing item. The system correctly rejected it without crashing.
- **Invalid Inputs:** Entered negative prices, negative quantities, and blank names. The system successfully caught these invalid inputs and prompted for re-entry without crashing.
