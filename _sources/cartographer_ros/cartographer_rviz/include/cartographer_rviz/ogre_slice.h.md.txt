# ogre_slice.h — OgreSlice class

`include/cartographer_rviz/ogre_slice.h` declares the `OgreSlice` class, which contains the OGRE code used to visualize one slice texture of a submap.

```cpp
class OgreSlice { ... };
```

Member functions are expected to be called from the OGRE thread.

## Free helper functions

- `Ogre::Vector3 ToOgre(const Eigen::Vector3d& v)` — converts an Eigen 3D vector to an OGRE `Vector3`.
- `Ogre::Quaternion ToOgre(const Eigen::Quaterniond& q)` — converts an Eigen quaternion to an OGRE `Quaternion`.

## Public interface

### Constructor

```cpp
OgreSlice(const cartographer::mapping::SubmapId& id, int slice_id,
          Ogre::SceneManager* const scene_manager,
          Ogre::SceneNode* const submap_node);
```

Attaches a scene node visualizing submap `id` to `submap_node` (which is expected to represent the submap frame). It creates a `ManualObject`, clones the source material `cartographer_ros/Submap`, and configures it to be unlit, double-sided (no culling), depth-biased, and without depth writes. Copying is deleted.

The destructor removes the cloned material and texture, and destroys the scene node and manual object.

### Members

- `Update(const cartographer::io::SubmapTexture& submap_texture)` — updates the slice's texture and pose from new submap data.
- `SetAlpha(float alpha)` — changes the submap opacity to `alpha`.
- `SetVisibility(bool visibility)` — sets the local visibility of this slice.
- `UpdateOgreNodeVisibility(bool submap_visibility)` — makes the scene node visible only if both the parent submap and this slice are visible.

## Private state

- The submap `id_` and `slice_id_`.
- `scene_manager_`, `submap_node_`, and `slice_node_` (the child node representing this slice).
- `manual_object_` — the textured quad that renders the slice.
- `texture_`, `material_` — the OGRE texture and cloned material.
- `visibility_` — the local visibility flag (defaults to `true`).
