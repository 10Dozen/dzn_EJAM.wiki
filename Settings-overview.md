dzn Extended Jamming (EJAM) may be run in 3 configurations and addon settings will be counted differently:

| | No ACE / ACE without Overheating | ACE with Overheating |
| --- | --- | --- |
| Jamming system | EJAM's custom | ACE |
| Addon Settings:  |
| `Unjam via EJAM only` | Always used | Overrides ACE |
| `Override jam chance` | Always used | Overrides ACE |
| `Overall jam chance` | Always used | Overrides ACE if `Override jam chance` enabled |
| `(Chance of) <malfunction>` | Always used | Always used |
| `Subsonic ammunition penalty` | Always used | Used if `Override jam chance` enabled |
| `Weapon settings` | Always used | Used if `Override jam chance` enabled |

### Overview

#### Unjam via EJAM only (dzn_EJAM_Force)
When enabled - prevent unjamming via ACE actions and make EJAM's system mandatory for use.

