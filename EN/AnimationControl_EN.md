# AnimationControl
AnimationControl is a panel for creating and playing object animations using keyframes.  
Xform transformations including translation, scaling, and rotation can be registered as keyframes and played back with interpolation between them.  
<p align="center">
    <img src="img/AnimationControl/01.png" width="35%">
</p>

---

## Settings
### Image Capture
- **Capture**
  - When set to On, each frame is saved as an image  
  - When Off, frames are not saved
- **Image File**
  - Specifies the base name of the image files to be saved  
  - Files are saved with sequential numbering
---

### Key Frame Animation
- **Interpolation**
  - Sets the number of interpolated frames between keyframes  
  - Larger values produce smoother animations  
  - The total number of animation frames is automatically updated
- **Total Key Frames**
  - Displays the number of registered keyframes
- **Total Animation Frames**
  - Displays the total number of frames including interpolation
---

## Keyboard Shortcuts
| Key | Function |
|------|------|
| x | Saves the current viewer state as a keyframe in memory |
| d | Deletes the last keyframe stored in memory |
| D | Deletes all keyframes stored in memory |
| M | Plays/pauses the animation of keyframes stored in memory |
| S | Saves the keyframes stored in memory to a file |
| L | Plays the animation of keyframes loaded from a file into memory |
---

## Behavior
- Transformations between keyframes are smoothly interpolated
- Rotation is calculated using spherical linear interpolation (SLERP) with quaternions
- The screen is updated frame by frame during playback
- When Capture is On, each frame is saved as a sequentially numbered image