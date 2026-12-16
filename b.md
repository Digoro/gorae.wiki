dockerd 로그 끝:
g="[graphdriver] trying configured driver: overlay2"
time="2026-12-16T02:41:56.255864813Z" level=info msg="Restoring containers: start."
time="2026-12-16T02:41:56.264871823Z" level=warning msg="Failed to find nft tool" error="exec: \"nft\": executable file not found in $PATH"
time="2026-12-16T02:41:56.264919289Z" level=info msg="Deleting nftables IPv4 rules" error="failed to find nft tool: exec: \"nft\": executable file not found in $PATH"
time="2026-12-16T02:41:56.264928214Z" level=info msg="Deleting nftables IPv6 rules" error="failed to find nft tool: exec: \"nft\": executable file not found in $PATH"
time="2026-12-16T02:41:56.638492862Z" level=info msg="Loading containers: done."
time="2026-12-16T02:41:56.649713851Z" level=warning msg="WARNING: No swap limit support"
time="2026-12-16T02:41:56.649764932Z" level=info msg="Docker daemon" commit=d47b4722349508a1cdad9fe684a649feedec33de containerd-snapshotter=false storage-driver=overlay2 version=29.10.2
time="2026-12-16T02:41:56.650165326Z" level=info msg="Initializing buildkit"
time="2026-12-16T02:41:56.651127607Z" level=warning msg="failed check for fsverity support" error="enable fsverity failed: operation not supported" path=/var/lib/docker/buildkit/content
time="2026-12-16T02:41:56.775715139Z" level=info msg="Completed buildkit initialization"
time="2026-12-16T02:41:56.782505087Z" level=info msg="Daemon has completed initialization"
time="2026-12-16T02:41:56.782587681Z" level=info msg="API listen on /var/run/docker.sock"
2026-12-16T02:44:57.000417Z  INFO gorae::engine: 엔진 상태 state=Error(EngineError { kind: StartTimeout, detail: "180초 동안 /_ping 응답 없음\
ndockerd 로그 끝:\ng=\
"[graphdriver] trying configured driver: overlay2\"\ntime=\"2026-12-16T02:41:56.255864813Z
\" level=info msg=\"Restoring containers: start.\"\ntime=\"2026-12-16T02:41:56.264871823Z\" level=warning msg=\
"Failed to find nft tool\" error=\"exec: \\\"nft\\\": executable file not found in $PATH\"\ntime=\"2026-12-16T02:41:56.264919289Z\"

 level=info msg=\"Deleting nftables IPv4 rules\" error=\"failed to find nft tool: exec: \\\"nft\\\": executable file not found in $PATH\"\ntime=\"2026-12-16T02:41:56.264928214Z\" level=info msg=\"Deleting nftables IPv6 rules\" error=\"failed to find nft tool: exec: \\\"nft\\\": executable file not found in $PATH\"\ntime=\"2026-12-16T02:41:56.638492862Z\" level=info msg=\"Loading containers: done.\"\ntime=\"2026-12-16T02:41:56.649713851Z\" level=warning msg=\"WARNING: No swap limit support\"\ntime=\"2026-12-16T02:41:56.649764932Z\" level=info msg=\"Docker daemon\" commit=d47b4722349508a1cdad9fe684a649feedec33de containerd-snapshotter=false storage-driver=overlay2 version=29.10.2\ntime=\"2026-12-16T02:41:56.650165326Z\" level=info msg=\"Initializing buildkit\"\ntime=\"2026-12-16T02:41:56.651127607Z\" level=warning msg=\"failed check for fsverity support\" error=\"enable fsverity failed: operation not supported\" path=/var/lib/docker/buildkit/content\ntime=\"2026-12-16T02:41:56.775715139Z\" level=info msg=\"Completed buildkit initialization\"\ntime=\"2026-12-16T02:41:56.782505087Z\" level=info msg=\"Daemon has completed initialization\"\ntime=\"2026-12-16T02:41:56.782587681Z\" level=info msg=\"API listen on /var/run/docker.sock\"" })
