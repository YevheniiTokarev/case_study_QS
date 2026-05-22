# Code Fix Summary

## 1. C++ Thread Code

The C++ code starts two separate threads. Each thread repeatedly executes a provided `Process()` function until one of the following happens: the shared `running` flag becomes `false` then`Process()` returns `true`and  the timeout is reached

Both threads share the same `std::atomic<bool>` flag. Therefore, when one thread sets `running` to `false`, the other thread also stops. The main issue was caused by capturing local variables by reference inside the thread lambda. Inside `StartThread()`, the thread uses `Process` and `timeout`. However, these objects belong to the `StartThread()` function scope. After `StartThread()` returns, the thread may still be running and may try to access objects that no longer exist.


Fix: Capture `Process` and `timeout` by value, but keep `running` by reference.


Also use `std::chrono::steady_clock` instead of `std::chrono::high_resolution_clock` for timeout measurements, because `steady_clock` is monotonic and better suited for measuring elapsed time.
![alt text](image.png)

## 2. Python Matrix Rotation Code

Issue : The original code overwrites matrix values too early. The matrix is modified while it is still being read. As a result, some original values are lost before they can be moved to their correct positions.

Fix: Use the standard in-place rotation approach:

1. Transpose the matrix
2. Reverse each row
![alt text](image-1.png)