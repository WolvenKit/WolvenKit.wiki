# Wolvenkit Features

where _native_ means implemented in Wolvenkit not using official modding tools.
No parenthetical comment means natively implemented in Wolvenkit.

## File I/O
| Feature  |Wolvenkit 7 (Red3)|Wolvenkit 8 (Red 4)|
|:----|:----:|:----:|
|Unbundle| ✅ (native) | ✅ (native) |
|Uncook| ✅ (wcc) | ❌ |
|Pack| ✅ (wcc + native) | ✅ (native) |
|Buffer editing| ✅ (flat compiled data) | ❌ |
||||
|Texture export| ✅ (wcc + native) | ✅ (native) |
|Texture import| ✅ (wcc + native) | ❌ (does not create new file) |
|Mesh export| ✅ (wcc) | ✅ (native) |
|Mesh import| ✅ (wcc) | ❌ (does not create new file) |
|CollisionCache export| ✅ | N.A. |
|CollisionCache import| ✅ (wcc) | N.A. |
|Animations|||
|Face export| ✅ (with an obscure fork) | ❌ (in progress) |
|Face import| ✅ (with an obscure fork) | ❌ (in progress) |
|Character export| ✅ (with an obscure fork) | ❌ (in progress) |
|Character import| ✅ (with an obscure fork) | ❌ (in progress) |
|Audio|||
|Opus export| N.A. | ✅  |
|Opus import| N.A. | ✅  |
|Wem export| ❓ | ✅  |
|Wem import| ❓ | ✅ (wwise) |
|Bnk export| ❓ | ❌ |
|Bnk import| ❓ | ❌ |

## Editing
| Feature  |Wolvenkit 7 (Red3)|Wolvenkit 8 (Red 4)|
|:----|:----:|:----:|
|string/location editor| ✅ | ✅ N.A. |
|journal editor| ✅ | N.A. |
|quest editor| ✅ | ❌ (in progress) |
||||
|Edit w2rc files| ✅ | ❌ (better UI in progress) [#457](https://github.com/WolvenKit/WolvenKit/issues/457)|
|Create new w2rc files| ✅ | ✅ |
||||
|Level renderer| ✅ | ❌ |

## Misc
| Feature  |Wolvenkit 7 (Red3)|Wolvenkit 8 (Red 4)|
|:----|:----:|:----:|
|Connect to the game| ✅ | ❌ |
