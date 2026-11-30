# Xiaomi 12T — PanVK G610 CSF research package

## What this package is
This is a **profile proposal + build workflow scaffold**, not a compiled Vulkan driver.
It does not contain `libvulkan_panfrost.so`, and it does not modify the phone's system Vulkan driver.

Target recorded from the supplied diagnostics:
- Xiaomi 12T (22071212AG), MediaTek MT6895 / Dimensity 8100-Ultra
- Mali-G610 MC6, GPU ID `0xa8670000`, Panfrost architecture v10
- CSF, Kbase UAPI 1.18, Linux 5.10.246
- ARM64, 4 KiB pages

## Important compatibility status
The public upstream repository has a `g610-v10-csf` profile, but it is explicitly marked
planned / not yet validated. Public tester notes include Mali-G610 MC6 devices with the same
GPU ID and Linux 5.10 family, but report DXVK adapter-selection failures associated with
BC texture-compression reporting and Android gralloc mapper access. Candidate fixes discussed
upstream are not equivalent to a validated Xiaomi 12T build.

The previous faux123 v1.1.9 binary hash matches the binary described in the diagnostic
summary, but its full 192-patch source series is not public. This package therefore cannot
recreate or patch that exact binary.

## Files
- `device-target.json` — target device manifest.
- `profiles/g610-v10-csf-xiaomi12t-proposal.json` — human-readable target profile proposal.
  The extra `_target` metadata is a proposal and may not be accepted by the upstream build scripts.
- `.github/workflows/build-panvk-g610.yml` — GitHub Actions build scaffold using the public
  `g610-v10-csf` profile.

## How to use
1. Create a fork of `zenithblue-oss/panvk-kbase-android`.
2. Add the workflow file to `.github/workflows/` in your fork.
3. Run it from GitHub Actions → Run workflow.
4. Download the artifact only if all build and validation steps succeed.
5. Test in an app/launcher that explicitly supports custom Vulkan ICD loading (for example,
   a compatible GameNative/Winlator setup). Do not expect Android's system Vulkan driver to
   be replaced globally without root.

## Safety and limitations
- No root, SELinux bypass, vendor blob copying, or system partition changes are included.
- A `.so` alone cannot repair inaccessible vendor gralloc mapper services.
- Keep optional Vulkan features disabled unless the device passes the corresponding tests.
- Before relying on the output, run PanProbe and the failing tests (`vertex_stores`,
  `large_draw`, `draw_params`) on the Xiaomi 12T itself.
- If the build fails at patch application or profile selection, do not force-apply patches;
  the public profile is still experimental for this target.

## Upstream references
- https://github.com/zenithblue-oss/panvk-kbase-android
- https://github.com/zenithblue-oss/panvk-kbase-android/blob/main/profiles/g610-v10-csf.json
- https://github.com/zenithblue-oss/panvk-kbase-android/blob/main/docs/universal/README.md
