g="[graphdriver] trying configured driver: overlay2"
time="2026-12-16T00:29:49.442376586Z" level=info msg="Restoring containers: start."
time="2026-12-16T00:29:49.454217012Z" level=warning msg="Failed to find nft tool" error="exec: \"nft\": executable file not found in $PATH"
time="2026-12-16T00:29:49.454277455Z" level=info msg="Deleting nftables IPv4 rules" error="failed to find nft tool: exec: \"nft\": executable file not found in $PATH"
time="2026-12-16T00:29:49.454285728Z" level=info msg="Deleting nftables IPv6 rules" error="failed to find nft tool: exec: \"nft\": executable file not found in $PATH"
time="2026-12-16T00:29:49.990355946Z" level=info msg="Loading containers: done."
time="2026-12-16T00:29:50.002784919Z" level=warning msg="WARNING: No swap limit support"
time="2026-12-16T00:29:50.002860583Z" level=info msg="Docker daemon" commit=d47b4722349508a1cdad9fe684a649feedec33de containerd-snapshotter=false storage-driver=overlay2 version=29.10.2
time="2026-12-16T00:29:50.003207436Z" level=info msg="Initializing buildkit"
time="2026-12-16T00:29:50.003826076Z" level=warning msg="failed check for fsverity support" error="enable fsverity failed: operation not supported" path=/var/lib/docker/buildkit/content
time="2026-12-16T00:29:50.067879086Z" level=info msg="Completed buildkit initialization"
time="2026-12-16T00:29:50.073340954Z" level=info msg="Daemon has completed initialization"
time="2026-12-16T00:29:50.073413929Z" level=info msg="API listen on /var/run/docker.sock"
2026-12-16T00:32:48.891052Z  INFO gorae::engine: 엔진 상태 state=Error(EngineError { kind: StartTimeout, detail: "180초 동안 /_ping 응답 없음\ndockerd 로그 끝:\ng=\"[graphdriver] trying configured driver: overlay2\"\ntime=\"2026-12-16T00:29:49.442376586Z\" level=info msg=\"Restoring containers: start.\"\ntime=\"2026-12-16T00:29:49.454217012Z\" level=warning msg=\"Failed to find nft tool\" error=\"exec: \\\"nft\\\": executable file not found in $PATH\"\ntime=\"2026-12-16T00:29:49.454277455Z\" level=info msg=\"Deleting nftables IPv4 rules\" error=\"failed to find nft tool: exec: \\\"nft\\\": executable file not found in $PATH\"\ntime=\"2026-12-16T00:29:49.454285728Z\" level=info msg=\"Deleting nftables IPv6 rules\" error=\"failed to find nft tool: exec: \\\"nft\\\": executable file not found in $PATH\"\ntime=\"2026-12-16T00:29:49.990355946Z\" level=info msg=\"Loading containers: done.\"\ntime=\"2026-12-16T00:29:50.002784919Z\" level=warning msg=\"WARNING: No swap limit support\"\ntime=\"2026-12-16T00:29:50.002860583Z\" level=info msg=\"Docker daemon\" commit=d47b4722349508a1cdad9fe684a649feedec33de containerd-snapshotter=false storage-driver=overlay2 version=29.10.2\ntime=\"2026-12-16T00:29:50.003207436Z\" level=info msg=\"Initializing buildkit\"\ntime=\"2026-12-16T00:29:50.003826076Z\" level=warning msg=\"failed check for fsverity support\" error=\"enable fsverity failed: operation not supported\" path=/var/lib/docker/buildkit/content\ntime=\"2026-12-16T00:29:50.067879086Z\" level=info msg=\"Completed buildkit initialization\"\ntime=\"2026-12-16T00:29:50.073340954Z\" level=info msg=\"Daemon has completed initialization\"\ntime=\"2026-12-16T00:29:50.073413929Z\" level=info msg=\"API listen on /var/run/docker.sock\"" })
2026-12-16T02:41:44.605584Z  INFO gorae::engine: 엔진 상태 state=Starting(CheckingWsl)
2026-12-16T02:41:45.587800Z  INFO gorae::engine::relay: 以묎퀎 ?쒖옉 port=2375
2026-12-16T02:41:45.587817Z  INFO gorae::engine: 엔진 상태 state=Starting(StartingDaemon)
2026-12-16T02:41:54.397224Z  INFO gorae::engine::network: CA 인증서 적용 ca=false target="/usr/local/share/ca-certificates/gorae-ca.crt"
2026-12-16T02:41:54.432118Z  INFO gorae::engine::daemon: dockerd 실행 pid=21044
2026-12-16T02:41:54.432176Z  INFO gorae::engine: 엔진 상태 state=Starting(WaitingForEngine)
2026-12-16T02:44:55.776982Z  INFO gorae::engine::daemon: dockerd 프로세스 종료 code=Some(1)
2026-12-16T02:44:57.000285Z  INFO gorae::engine::relay: 以묎퀎 以묒? port=2375
2026-12-16T02:44:57.000399Z ERROR gorae::engine: 엔진 시작 실패 error=Docker 엔진이 제한 시간 안에 응답하지 않았습니다: 180초 동안 /_ping 응답 없음