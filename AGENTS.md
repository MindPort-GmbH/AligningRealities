# Registration and Calibration

This package owns controller-tip calibration and registration of physical objects in Unity. Keep reusable implementation in Runtime. Maintain the importable VR Registration Sample in Samples~/RegistrationSample. Preserve the package ID, sample references, controller-tip asset and attribution. Follow [README.md](README.md) for the registration procedure and [package.json](package.json) for Meta XR, OpenXR and XR Management dependencies.

For changes to point selection, controller poses or registration transforms, import the sample into a compatible consuming project and inspect DemoScene. Exercise the affected calibration, marking or alignment step. Record the headset and controller used for physical checks. If only editor checks were available, identify which physical check remains. Keep VIRTOSHA scene wiring and device-specific host configuration in the consuming project.
