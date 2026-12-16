g="[graphdriver] trying configured driver: overlay2"
time="2026-12-16T04:11:21.011437748Z" level=info msg="Restoring containers: start."
time="2026-12-16T04:11:21.020351227Z" level=warning msg="Failed to find nft tool" error="exec: \"nft\": executable file not found in $PATH"
time="2026-12-16T04:11:21.020419368Z" level=info msg="Deleting nftables IPv4 rules" error="failed to find nft tool: exec: \"nft\": executable file not found in $PATH"
time="2026-12-16T04:11:21.020428953Z" level=info msg="Deleting nftables IPv6 rules" error="failed to find nft tool: exec: \"nft\": executable file not found in $PATH"
time="2026-12-16T04:11:21.547961419Z" level=info msg="Loading containers: done."
time="2026-12-16T04:11:21.566553853Z" level=warning msg="WARNING: No swap limit support"
time="2026-12-16T04:11:21.566620179Z" level=info msg="Docker daemon" commit=d47b4722349508a1cdad9fe684a649feedec33de containerd-snapshotter=false storage-driver=overlay2 version=29.10.2
time="2026-12-16T04:11:21.567017140Z" level=info msg="Initializing buildkit"
time="2026-12-16T04:11:21.567827305Z" level=warning msg="failed check for fsverity support" error="enable fsverity failed: operation not supported" path=/var/lib/docker/buildkit/content
time="2026-12-16T04:11:21.655463969Z" level=info msg="Completed buildkit initialization"
time="2026-12-16T04:11:21.663060257Z" level=info msg="Daemon has completed initialization"
time="2026-12-16T04:11:21.663168033Z" level=info msg="API listen on /var/run/docker.sock"
2026-12-16T04:14:21.535329Z  INFO gorae::engine: 엔진 상태 state=Error(EngineError { kind: StartTimeout, detail: "180초 동안 /_ping 응답 없음\n마지막 확인 결과(6번째 시도): 요청을 보냈지만 30초 안에 응답이 끝나지 않음(받은 338바이트)\ndockerd 로그 끝:\ng=\"[graphdriver] trying configured driver: overlay2\"\ntime=\"2026-12-16T04:11:21.011437748Z\" level=info msg=\"Restoring containers: start.\"\ntime=\"2026-12-16T04:11:21.020351227Z\" level=warning msg=\"Failed to find nft tool\" error=\"exec: \\\"nft\\\": executable file not found in $PATH\"\ntime=\"2026-12-16T04:11:21.020419368Z\" level=info msg=\"Deleting nftables IPv4 rules\" error=\"failed to find nft tool: exec: \\\"nft\\\": executable file not found in $PATH\"\ntime=\"2026-12-16T04:11:21.020428953Z\" level=info msg=\"Deleting nftables IPv6 rules\" error=\"failed to find nft tool: exec: \\\"nft\\\": executable file not found in $PATH\"\ntime=\"2026-12-16T04:11:21.547961419Z\" level=info msg=\"Loading containers: done.\"\ntime=\"2026-12-16T04:11:21.566553853Z\" level=warning msg=\"WARNING: No swap limit support\"\ntime=\"2026-12-16T04:11:21.566620179Z\" level=info msg=\"Docker daemon\" commit=d47b4722349508a1cdad9fe684a649feedec33de containerd-snapshotter=false storage-driver=overlay2 version=29.10.2\ntime=\"2026-12-16T04:11:21.567017140Z\" level=info msg=\"Initializing buildkit\"\ntime=\"2026-12-16T04:11:21.567827305Z\" level=warning msg=\"failed check for fsverity support\" error=\"enable fsverity failed: operation not supported\" path=/var/lib/docker/buildkit/content\ntime=\"2026-12-16T04:11:21.655463969Z\" level=info msg=\"Completed buildkit initialization\"\ntime=\"2026-12-16T04:11:21.663060257Z\" level=info msg=\"Daemon has completed initialization\"\ntime=\"2026-12-16T04:11:21.663168033Z\" level=info msg=\"API listen on /var/run/docker.sock\"" })
2026-12-16T04:26:11.054063Z  INFO gorae::engine: 엔진 상태 state=Starting(CheckingWsl)
2026-12-16T04:26:12.158624Z  INFO gorae::engine::relay: 중계 시작 port=2375
2026-12-16T04:26:12.158649Z  INFO gorae::engine: 엔진 상태 state=Starting(StartingDaemon)
2026-12-16T04:26:20.620387Z  INFO gorae::engine::network: CA 인증서 적용 ca=false target="/usr/local/share/ca-certificates/gorae-ca.crt"
2026-12-16T04:26:21.682898Z  INFO gorae::engine::daemon: dockerd 실행 pid=11900
2026-12-16T04:26:21.682934Z  INFO gorae::engine: 엔진 상태 state=Starting(WaitingForEngine)
2026-12-16T04:26:51.698993Z  INFO gorae::engine: 엔진 응답 확인 실패 attempt=1 elapsed_s=30 reason=요청을 보냈지만 30초 안에 응답이 끝나지 않음(받은 0바이트)
2026-12-16T04:26:51.906030Z  WARN gorae::engine::relay: 중계 연결에서 응답을 받지 못했거나 중계기가 오류를 냈습니다 id=1 pooled=false sent=56 received=0 ms=30220 exit=Some(2) stderr=gorae-relay: /var/run/docker.sock 연결 실패: No such file or directory (os error 2) up_err=None down_err=None
2026-12-16T04:27:21.969884Z  INFO gorae::engine: 엔진 응답 확인 실패 attempt=2 elapsed_s=60 reason=요청을 보냈지만 30초 안에 응답이 끝나지 않음(받은 338바이트)
2026-12-16T04:30:15.134848Z  INFO gorae::integration: Docker 연동을 껐습니다
2026-12-16T04:32:48.952127Z  INFO gorae::integration: Docker 연동을 켰습니다 host=tcp://127.0.0.1:2375
2026-12-16T04:33:10.087264Z  INFO gorae::engine: 엔진 상태 state=Starting(CheckingWsl)
2026-12-16T04:33:11.961135Z  INFO gorae::engine: 엔진 상태 state=Starting(Importing)
2026-12-16T04:33:29.484654Z  INFO gorae::engine: 배포판 import 완료 ms=17523 dir=D:\gorae
2026-12-16T04:33:29.505203Z  INFO gorae::engine::relay: 중계 시작 port=2375
2026-12-16T04:33:29.505231Z  INFO gorae::engine: 엔진 상태 state=Starting(StartingDaemon)
2026-12-16T04:33:34.598580Z  INFO gorae::engine::network: CA 인증서 적용 ca=false target="/usr/local/share/ca-certificates/gorae-ca.crt"
2026-12-16T04:33:34.672125Z  INFO gorae::engine::daemon: dockerd 실행 pid=10916
2026-12-16T04:33:34.672219Z  INFO gorae::engine: 엔진 상태 state=Starting(WaitingForEngine)
2026-12-16T04:34:04.675427Z  INFO gorae::engine: 엔진 응답 확인 실패 attempt=1 elapsed_s=30 reason=요청을 보냈지만 30초 안에 응답이 끝나지 않음(받은 0바이트)
2026-12-16T04:34:05.061205Z  WARN gorae::engine::relay: 중계 연결에서 응답을 받지 못했거나 중계기가 오류를 냈습니다 id=1 pooled=false sent=56 received=0 ms=30382 exit=Some(2) stderr=gorae-relay: /var/run/docker.sock 연결 실패: No such file or directory (os error 2) up_err=None down_err=None
2026-12-16T04:34:34.944119Z  INFO gorae::engine: 엔진 응답 확인 실패 attempt=2 elapsed_s=60 reason=요청을 보냈지만 30초 안에 응답이 끝나지 않음(받은 338바이트)
2026-12-16T04:36:36.021329Z  INFO gorae::engine::daemon: dockerd 프로세스 종료 code=Some(1)
2026-12-16T04:36:38.011871Z  INFO gorae::engine::relay: 중계 중지 port=2375
2026-12-16T04:36:38.011911Z ERROR gorae::engine: 엔진 시작 실패 error=Docker 엔진이 제한 시간 안에 응답하지 않았습니다: 180초 동안 /_ping 응답 없음
마지막 확인 결과(6번째 시도): 요청을 보냈지만 30초 안에 응답이 끝나지 않음(받은 338바이트)
dockerd 로그 끝:
g="[graphdriver] trying configured driver: overlay2"
time="2026-12-16T04:33:37.419957454Z" level=info msg="Restoring containers: start."
time="2026-12-16T04:33:37.443854036Z" level=warning msg="Failed to find nft tool" error="exec: \"nft\": executable file not found in $PATH"
time="2026-12-16T04:33:37.444345868Z" level=info msg="Deleting nftables IPv4 rules" error="failed to find nft tool: exec: \"nft\": executable file not found in $PATH"
time="2026-12-16T04:33:37.444394111Z" level=info msg="Deleting nftables IPv6 rules" error="failed to find nft tool: exec: \"nft\": executable file not found in $PATH"
time="2026-12-16T04:33:37.872976996Z" level=info msg="Loading containers: done."
time="2026-12-16T04:33:37.891635816Z" level=warning msg="WARNING: No swap limit support"
time="2026-12-16T04:33:37.891763736Z" level=info msg="Docker daemon" commit=d47b4722349508a1cdad9fe684a649feedec33de containerd-snapshotter=false storage-driver=overlay2 version=29.10.2
time="2026-12-16T04:33:37.892362778Z" level=info msg="Initializing buildkit"
time="2026-12-16T04:33:37.893601488Z" level=warning msg="failed check for fsverity support" error="enable fsverity failed: operation not supported" path=/var/lib/docker/buildkit/content
time="2026-12-16T04:33:38.255144198Z" level=info msg="Completed buildkit initialization"
time="2026-12-16T04:33:38.266968902Z" level=info msg="Daemon has completed initialization"
time="2026-12-16T04:33:38.267131254Z" level=info msg="API listen on /var/run/docker.sock"
2026-12-16T04:36:38.011924Z  INFO gorae::engine: 엔진 상태 state=Error(EngineError { kind: StartTimeout, detail: "180초 동안 /_ping 응답 없음\n마지막 확인 결과(6번째 시도): 요청을 보냈지만 30초 안에 응답이 끝나지 않음(받은 338바이트)\ndockerd 로그 끝:\ng=\"[graphdriver] trying configured driver: overlay2\"\ntime=\"2026-12-16T04:33:37.419957454Z\" level=info msg=\"Restoring containers: start.\"\ntime=\"2026-12-16T04:33:37.443854036Z\" level=warning msg=\"Failed to find nft tool\" error=\"exec: \\\"nft\\\": executable file not found in $PATH\"\ntime=\"2026-12-16T04:33:37.444345868Z\" level=info msg=\"Deleting nftables IPv4 rules\" error=\"failed to find nft tool: exec: \\\"nft\\\": executable file not found in $PATH\"\ntime=\"2026-12-16T04:33:37.444394111Z\" level=info msg=\"Deleting nftables IPv6 rules\" error=\"failed to find nft tool: exec: \\\"nft\\\": executable file not found in $PATH\"\ntime=\"2026-12-16T04:33:37.872976996Z\" level=info msg=\"Loading containers: done.\"\ntime=\"2026-12-16T04:33:37.891635816Z\" level=warning msg=\"WARNING: No swap limit support\"\ntime=\"2026-12-16T04:33:37.891763736Z\" level=info msg=\"Docker daemon\" commit=d47b4722349508a1cdad9fe684a649feedec33de containerd-snapshotter=false storage-driver=overlay2 version=29.10.2\ntime=\"2026-12-16T04:33:37.892362778Z\" level=info msg=\"Initializing buildkit\"\ntime=\"2026-12-16T04:33:37.893601488Z\" level=warning msg=\"failed check for fsverity support\" error=\"enable fsverity failed: operation not supported\" path=/var/lib/docker/buildkit/content\ntime=\"2026-12-16T04:33:38.255144198Z\" level=info msg=\"Completed buildkit initialization\"\ntime=\"2026-12-16T04:33:38.266968902Z\" level=info msg=\"Daemon has completed initialization\"\ntime=\"2026-12-16T04:33:38.267131254Z\" level=info msg=\"API listen on /var/run/docker.sock\"" })
