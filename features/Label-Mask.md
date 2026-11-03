### Label Mask

Label Mask is a filter layer on top of a label source that will give more granular control over when an annotation is valid.
The label mask settings are configured via the `Mode Settings > Label Mask` panel, and are configurable per-source. The 
settings will be saved in the project settings, per source. 

Current label mask are the following:

1. Locked IDs
2. Segment Filter Whitelist
3. Segment Filter Blacklist

#### Locked IDs

When an IDs is locked, it is no longer able to be modified by painting over it. It is also not possible to paint _with_
a locked ID selected. There is an override to allow painting over locked labels in the 
`Mode Settings > Label Mask > Paint over locked labels`

>Painting over an ID before and after locking it
> 
>![Painting over an ID before and after locking it](features/lock-paint.gif)

#### Segment Filter

A segment filter allows for similar restriction to the Locked IDs, but is more flexible. It will allow you to specify a 
set of segment IDs to filter with, and a few options for the type of filter to apply. 

1. ##### Whitelist
    A whitelist segment filter is an explicit list of IDs that are allowed to be modified. This means any ID in the list
    **can** be overwritten, or changed.
    - Some Examples:
        - a whitelist of `0` will only allow edits to the background. That is to say, no existing labels can be overwritten
        - a whitelist of `1,3,5` will allow those labels to be modified, but not say `2`, `4`, or even the background (`0`)
2. ##### Blacklist
    A blacklist segment filter will explicitly reject any annotation attempts over segment IDs in the list. This is 
    effectively the inverse filter of a whitelist.
    - For example:
        - a blacklist of `0` will reject any attempt to modify the background. That means only existing labels will be editable

