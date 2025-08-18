Got it ✅
Here’s a clean **Markdown (md) format** with only the **important points** on **Void Pointer in C**:

````md
# Void Pointer in C

- **Definition**:  
  A void pointer is a **type-less (generic) pointer** that can hold the address of any data type.

- **Declaration**:  
  ```c
  void *ptr;
````

* **Key Properties**:

  * Can store address of any data type (int, float, char, struct).
  * **Cannot be dereferenced directly**.
  * Must be **typecasted** before dereferencing.

* **Example**:

  ```c
  int a = 10;
  void *ptr = &a;
  printf("%d", *(int *)ptr);
  ```

* **Uses**:

  * Generic functions.
  * Dynamic memory allocation (`malloc`, `calloc`, `realloc`).
  * Data structures handling multiple data types.

* **Summary**:
  Void pointer = **Universal pointer** in C.

```

