# Hetzner static deployment

The public hostname is `venice-bench.cloudunlocked.com`. Cloudflare Access permits only Daniel's account. The Cloudflare tunnel forwards to `http://127.0.0.1:3343`; the exact Workers route disables the `*.cloudunlocked.com/*` launcher for this hostname. Keep Access in place before publishing or changing the tunnel route.

The server keeps deployment files in `/opt/venice-bench`. `current` points at an immutable snapshot directory in `releases/`, and Compose serves it through a read-only Nginx container bound to loopback. The historical `results/` directory is not in Git. Preserve it when making a new snapshot.

To build a replacement release on the server, start from a clean Git archive of the intended commit, copy the preserved `results/` tree from the prior build, then run `npm ci`, `npm run typecheck`, and `VENICE_OFFLINE_SNAPSHOT=1 npm run snapshot` with Node 22. Check that all eight pages and sample `/run/.../report.html` paths work on loopback. Copy `dist/` to a new release directory, atomically move `current` to it, and restart the Compose service only if needed. Retain the previous release for rollback.

The offline snapshot deliberately avoids querying the Venice API. It labels the model catalog as an offline snapshot and shows saved pricing entries. Fresh catalog data and new benchmark runs require a separate authorized API run; do not mistake old results for a live benchmark.

Rollback: point `/opt/venice-bench/current` at the previous release and verify `curl -I http://127.0.0.1:3343/`. Public unauthenticated requests should redirect to Cloudflare Access login.
