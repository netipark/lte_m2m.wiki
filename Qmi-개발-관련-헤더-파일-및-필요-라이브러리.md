##### 1. 관련 헤더파일

```
root@allinone:/usr/include/libqmi-glib# ls -al
total 836
drwxr-xr-x  2 root root   4096 May 29 07:48 .
drwxr-xr-x 63 root root  20480 Jun  7 12:45 ..
-rw-r--r--  1 root root   1908 May  7  2015 libqmi-glib.h
-rw-r--r--  1 root root   3556 May  7  2015 qmi-client.h
-rw-r--r--  1 root root   9276 May  7  2015 qmi-device.h
-rw-r--r--  1 root root 114117 May  7  2015 qmi-dms.h
-rw-r--r--  1 root root  12965 May  7  2015 qmi-enums-dms.h
-rw-r--r--  1 root root   4981 May  7  2015 qmi-enums.h
-rw-r--r--  1 root root  35245 May  7  2015 qmi-enums-nas.h
-rw-r--r--  1 root root   5572 May  7  2015 qmi-enums-oma.h
-rw-r--r--  1 root root   5288 May  7  2015 qmi-enums-pbm.h
-rw-r--r--  1 root root   8179 May  7  2015 qmi-enums-pds.h
-rw-r--r--  1 root root   2842 May  7  2015 qmi-enums-private.h
-rw-r--r--  1 root root  11793 May  7  2015 qmi-enums-uim.h
-rw-r--r--  1 root root   2629 May  7  2015 qmi-enums-wda.h
-rw-r--r--  1 root root  63416 May  7  2015 qmi-enums-wds.h
-rw-r--r--  1 root root  20235 May  7  2015 qmi-enums-wms.h
-rw-r--r--  1 root root  65757 May  7  2015 qmi-enum-types.h
-rw-r--r--  1 root root  18395 May  7  2015 qmi-errors.h
-rw-r--r--  1 root root    880 May  7  2015 qmi-error-types.h
-rw-r--r--  1 root root  10431 May  7  2015 qmi-flags64-dms.h
-rw-r--r--  1 root root   9998 May  7  2015 qmi-flags64-nas.h
-rw-r--r--  1 root root   1503 May  7  2015 qmi-flags64-types.h
-rw-r--r--  1 root root  14066 May  7  2015 qmi-message.h
-rw-r--r--  1 root root 131096 May  7  2015 qmi-nas.h
-rw-r--r--  1 root root  22412 May  7  2015 qmi-oma.h
-rw-r--r--  1 root root  19071 May  7  2015 qmi-pbm.h
-rw-r--r--  1 root root  35121 May  7  2015 qmi-pds.h
-rw-r--r--  1 root root   2092 May  7  2015 qmi-proxy.h
-rw-r--r--  1 root root  22244 May  7  2015 qmi-uim.h
-rw-r--r--  1 root root   8103 May  7  2015 qmi-utils.h
-rw-r--r--  1 root root   2221 May  7  2015 qmi-version.h
-rw-r--r--  1 root root  11641 May  7  2015 qmi-wda.h
-rw-r--r--  1 root root  51247 May  7  2015 qmi-wds.h
-rw-r--r--  1 root root  39422 May  7  2015 qmi-wms.h
root@allinone:/usr/include/libqmi-glib# 
```

##### 2. 빌드 시 필요한 기본 라이브러리
* apt-get을 통해 다운로드 및 설치 필요

```
apt-get install libglib2.0-dev
apt-get install libqmi-utils
apt-get install libqmi-glib-dev
```

