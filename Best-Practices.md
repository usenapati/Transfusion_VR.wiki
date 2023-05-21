# File Best Practices

## File Structure

Until otherwise decided by the group, our general file structure will be as follows:

- **Content** - this contains a folder called Transfusion that contains all of our custom code/assets, as well as other folders for third party code/assets named accordingly
  - **Transfusion** - The main folder containing our code/assets - you'll _almost always_ be working out of this folder
    - **\<Asset Type\>** - Within our Transfusion content folder we'll break down by asset type first - so there'll be a "Blueprints" folder and a "Models" folder*
      - **\<Feature Name\>** - within an asset type folder, the files are again broken down this time by feature. Related files should go together.

\*NOTE - if one asset consists of a collection of files that are highly dependent on each other, it might be better in that case to keep them together. A good example of this is within the `Content>Transfusion>Models` folder, where each asset has a folder that contains the static/skeletal mesh, the skeleton if applicable, and all the needed materials for that specific asset. 

This means folders like `Content>Transfusion>Materials` are more for "generic" assets that stand alone or impact so many other assets that they must be found individually.


## File Naming Conventions
\*NOTE - not all existing files will meet these conventions - we're writing them down for a reason 😁 

| Asset Type            | Prefix    | Notes      |
|-----------------------|-----------|------------|
| Animation Blend Space | `ABS_`    |            |
| Animation Blueprint   | `ABP_`    |            |
| Animation Montage     | `AM_`     | Not many of these currently have a prefix, but they seem to be easily confused with sequences |
| Animation Sequence    | `AS_`     | Not many of these currently have a prefix, but they seem to be easily confused with montages |
| Behavior Tree         | `BT_`     |            |
| Blackboard            | `BB_`     |            |
| Blueprint             | `BP_`     |            |
| Color Curve           | `Curve_`  | Little non-standard but already consistent in the proejct           |
| Enum                  | `E_`      |            |
| Haptic Feedback Curve | `HF_`     |            |
| Haptic Sound Curve    | `HS_`     | Could use `H_` for all haptics, but this method separates the different types |
| Interface             | `I_`      |            |
| Material              | `M_`      |            |
| Skeleton              | `SK_`     |            |
| Skeletal Mesh         | `SKM_`    |            |
| Sound Concurrency     | `SCON_`   |            |
| Sound Cue             | `SC_`     |            |
| Sound Wave            | `SFX_`    |            |    
| Static Mesh           | `SM_`     |            |
| Texture               | `T_`      |            |