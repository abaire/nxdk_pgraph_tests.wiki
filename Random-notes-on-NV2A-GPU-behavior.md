# A collection of raw notes on the operation of the NV2A

##  Interaction of GPU tiles and 0x9F image blits

When blitting to a surface that starts within a configured GPU tile (presumably one configured in PGRAPH via RDI, but it seems that these should always be kept in sync with the PFB configuration) any writes beyond the end of the tile will be truncated and will set a GPU exception.

These exceptions will generally trigger an interrupt, but the interrupt behavior may be suppressed by clearing bits 10 and 11 of PGRAPH register `0x880`.
