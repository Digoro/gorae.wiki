Get-ItemProperty 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\EdgeUpdate\Clients\{F3017226-FE2A-4295-8BDF-00C3A9A7E4C5}','HKCU:\Software\Microsoft\EdgeUpdate\Clients\{F3017226-FE2A-4295-8BDF-00C3A9A7E4C5}' -ErrorAction SilentlyContinue | Select-Object pv



# 1) wsl.exe 실행이 얼마나 걸리나 (이 PC에서는 약 0.1초)
Measure-Command { wsl -d gorae -u root --exec /bin/true } | Select-Object TotalSeconds

# 2) 중계 프로그램이 있고 실행되나
wsl -d gorae -u root --exec /bin/ls -l /usr/local/bin/gorae-relay /var/run/docker.sock

# 3) dockerd에 직접 ping (중계를 거쳐서)
Measure-Command { "GET /_ping HTTP/1.1`r`nHost: docker`r`nConnection: close`r`n`r`n" | wsl -d gorae -u root --exec /usr/local/bin/gorae-relay } | Select-Object TotalSeconds