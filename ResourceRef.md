## ResourceRef

A **ResourceRef** is a _resource pointer_ used by the engine to reference game resources in a unified way.

A `ResourceRef` identifies a resource by **package**, **type**, and **key**, and can be represented in **two different formats**, depending on the usage context.

* * *

## 1\. Descriptor Format (TOML)

The **descriptor format** is a structured representation of `ResourceRef` written in **TOML**.  
It is primarily used **inside data packs**, where readability, clarity, and extensibility are important.

### Example

```toml
[texture]
packId = "@self"
resourceType = "texture"
resourceKey = "tiles/dirt.png"

```

### Characteristics

-   Structured and explicit
    
-   Easy to read and maintain
    
-   Suitable for data packs and configuration files
    
-   Allows future extensions without breaking compatibility
    

* * *

## 2\. Inline Format

The **inline format** is a compact, single-line representation of `ResourceRef`.  
It is mainly used in the **in-game console** as command arguments, and is occasionally used inside data packs for convenience.

### Example

```text
#texture:@self:tiles/dirt.png
```

### Characteristics

-   Compact and human-typable
    
-   Designed for console input and quick references
    
-   Flat representation of `ResourceRef`
    
-   Optimized for brevity rather than readability
    

* * *