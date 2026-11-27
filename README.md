# OnePlus_General_Cache

Shared build-cache storage for [OnePlus_KernelSU_SUSFS](https://github.com/LingLuo17/OnePlus_KernelSU_SUSFS) and its forks.

The kernel build workflows no longer keep caches in their own repository. Instead they read from and write to the GitHub Releases of this repo:

| Release tag       | Contents                                                                 |
|-------------------|--------------------------------------------------------------------------|
| `toolchain-cache` | clang / rust / build-tools / AnyKernel3 / SUSFS source archives          |
| `ccache-cache`    | per-device compiler cache (`cache-<ksu>-v3-<model>-<os>-<ver>-<clang>`) |

## For fork maintainers

Reading works out of the box: the releases are public, so forks pick up the shared cache automatically.

**Writing requires a token.** `GITHUB_TOKEN` is scoped to your own repository and cannot push here. Create a fine-grained PAT with *Contents: Read and write* on this repo and add it as the `CACHE_REPO_TOKEN` secret in your fork. Without it, builds run normally but skip saving new caches (you'll see a warning instead of a failure).

To use a different cache repo, set the `CACHE_REPO` repository variable to `owner/name`.

## Do not delete

The releases here are the live cache; deleting them forces every fork to re-download toolchains from upstream.
