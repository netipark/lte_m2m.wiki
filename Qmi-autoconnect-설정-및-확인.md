##### 1. autoconnect 모드 확인 방법

```
qmicli -d /dev/cdc-wdm0 --wds-get-autoconnect-settings
[06 Sep 2017, 16:59:26] -Warning ** [/dev/cdc-wdm0] requested auto mode but no MBIM QMUX support available
Autoconnect settings retrieved:
        Status: 'disabled'
        Roaming: 'allowed'
```

##### 2. autoconnect 모드 활성화 방법

```
qmicli -d /dev/cdc-wdm0 --wds-set-autoconnect-settings=enabled
[06 Sep 2017, 17:00:08] -Warning ** [/dev/cdc-wdm0] requested auto mode but no MBIM QMUX support available
Autoconnect settings updated

qmicli -d /dev/cdc-wdm0 --wds-get-autoconnect-settings
[06 Sep 2017, 17:00:11] -Warning ** [/dev/cdc-wdm0] requested auto mode but no MBIM QMUX support available
Autoconnect settings retrieved:
        Status: 'enabled'
        Roaming: 'allowed'
```

######  ※ autoconnect 모드 활성화(enabled) 시 wds-start-network 명령 수행 불필요
* wds-start-network 수행 시 무응답 상태 발생 가능

######  ※ qmicli 최신 버전에서 위 명령 지원(git을 통해 최신 소스코드 다운로드 및 빌드 필요)
