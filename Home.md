Welcome to the Paintera Wiki!

[![Latest Release](https://img.shields.io/github/v/release/saalfeldlab/paintera?label=Latest%20Release)](https://github.com/saalfeldlab/paintera/releases/latest)

## What's New
### 2.3.0
[![GitHub release](https://img.shields.io/badge/release-2.3.0-blue)](https://github.com/saalfeldlab/paintera/releases/tag/paintera-2.3.0)


1. Locking Segments now prevents modifcations to the locked segment, including:
    - Paint actions
    - Shape Interpolation
    - Merge/Split fragments
    - **Can override with `Paint over locked label` check in `Mode Settings > Label Mask`**
2. "Locked Segments" List in `Fragment Selection`
    - Double-click to activate segment
    - "Go To" and "Unlock" buttons
3. Locked Segment visibility toggleable with `D`
4. Locking segments with `L` now toggles lock state for all selected segments
5. Segment Filter Whitelist/Blacklist (read more: [Label Mask](features/Label-Mask))
    - Whitelist
        - When toggled on, annotations will only be accepted over segment IDs specified in the ID field.
    - Blacklist
        - When toggled on, annotations will always be rejected over any segment IDs specified in the ID field.
    - **NOTE**: This annotation filter affects ALL annotation operations, including:
        - Paint
        - Shape Interpolation
        - SAM
        - Expand/Shrink/Smooth
        - Fill2D/Fill3D

    > [!WARNING]
    > Be careful when accepting a shape interpolation volume annotation over a volume containing locked segments, or 
    > filtered out IDs via the Segment Filter Whitelist/Blacklist. It may result in large portions of the annotation not being
    > applied if it is over a locked ID, a blacklisted ID, or if your whitelist IDs don't include the IDs you are intended to 
    > annotate over.
    >
    > If you realize this during shape interpolation, before accepting the interpolation volume, you can modify the `Label Mask`
    > configuration in `Mode Settings` in the bottom right of the panel. 

6. "**Metrics > Export IDs...**" Menu action
7. Certain known invalid states will trigger warning notifications when attempting an invalid action
    - e.g. Painting with no label selected, Expand action with Segment Filter toggled on with empty whitelist, etc. 

