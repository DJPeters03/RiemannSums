# Triangle Riemann Sum --- Version History

This project explores different methods of approximating the area of a
triangle using Riemann sums and related subdivision techniques. Each
version refines the visualization, accuracy control, or animation style.

## Version Comparisons

### **triangle_riemann.html (Base Version)**

-   Approximates area using **upper Riemann sums** with vertical
    rectangles.\
-   Uses odd-numbered slice counts from **1 → 999**.\
-   Animation steps through rectangle counts sequentially with a fixed
    delay.\
-   Stops automatically after 999 rectangles.

------------------------------------------------------------------------

### **triangle_riemann (1).html**

-   **Different algorithm entirely**: approximates area using **small
    triangles from a grid**, not rectangles.\
-   Builds a grid inside the bounding box, subdivides into thousands of
    small triangles, and selects those inside the main triangle.\
-   Adds them one by one until **999 are drawn** or area stabilizes.\
-   Produces a **filling-in effect** rather than vertical slicing.

------------------------------------------------------------------------

### **triangle_riemann (2).html**

-   Same approach as the base version, but slice counts are capped at
    **301** instead of 999.\
-   Rectangles align more closely to the triangle edges by starting at
    the **minimum y-value per slice**.\
-   Visual accuracy improved in rectangle placement.

------------------------------------------------------------------------

### **triangle_riemann (3).html**

-   Maximum slices raised to **701**.\
-   Adds an **early stop condition**: animation halts when relative
    error ≤ 0.01% (1e-4).\
-   Introduces **dynamic animation speed**:
    -   Slower at the start (100ms delay).\
    -   Speeds up after \~100 rectangles (50ms delay).

------------------------------------------------------------------------

### **triangle_riemann (4).html**

-   Removes fixed maximum rectangle count.\
-   Iteration continues **indefinitely until accuracy reaches 0.1%
    (99.9%)**.\
-   Uses a **counter-based system** instead of a prebuilt array of slice
    counts.\
-   Error-based stopping makes it adaptive, not limited by an arbitrary
    slice cap.

------------------------------------------------------------------------

### **triangle_riemann (5).html**

-   Similar adaptive stopping (0.1% error threshold).\
-   Adds **progressive speed boosts**:
    -   Starts at 100ms delay.\
    -   Doubles speed at slice milestones: n ≥ 101, 701, 1301, 2301
        (down to \~6ms).\
-   Allows far more refinement than earlier versions.

------------------------------------------------------------------------

## Summary of Evolution

-   **Base:** Fixed 999 slices.\
-   **V1:** Grid-based triangle subdivision instead of rectangles.\
-   **V2:** Cleaner rectangle placement, capped at 301.\
-   **V3:** Early stop at 0.01% error.\
-   **V4:** Adaptive with no cap, stop at 0.1% error.\
-   **V5:** Same as V4 but with faster speed scaling.

✅ Use this README to understand the differences between versions, track
project evolution, or decide which variant best fits your needs
(teaching accuracy, animation smoothness, or alternative approximation
methods).
