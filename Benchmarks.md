The following benchmarks aim to provide an approximate reference for USB armory
CPU performance.

Please keep in mind that all benchmarks are affected by a multitude of factors
including, and not limited to, compilation options, kernel options and
configuration, running processes, etc. These results provide only an
approximate reference and should be taken with a grain of salt.

All tests have been performed under Arch Linux ARM.

## USB armory Mk I variants

The USB armory Mk I i.MX53 CPU is an ARM Cortex-A8, with an approximate
efficiency rating of 2.0 DMIPS/MHz.

The i.MX53 CPU clocks by default at 800 MHz, depending on the mounted SoC model
the CPU can be optionally clocked at 1 GHz.

Production runs (batch number 0415) mounting the automotive version (i.MX534,
P/N MCIMX534AVV8C), which is officially advertised with a clock of 800 MHz,
have been positively tested running with a 1 GHz clock with no issues.

Production runs (batch numbers 1315, 4115, 0416, 3516) mounting the consumer
version (i.MX535, P/N MCIMX535DVV1C) are officially advertised with a clock of
1 GHz.

Production runs (batch numbers 4817, 1518) mounting the industrial version
(i.MX537, P/N MCIMX537CVV8C) are officially advertised with a clock of 800 MHz.

## nbench

The [nbench](https://github.com/santoshsk007/nbench) utility is compiled with the following gcc flags:
```
-s -static -Wall -O3 -mfpu=neon -mfloat-abi=hard -mcpu=cortex-a8 -mtune=cortex-a8 -fomit-frame-pointer -marm -funroll-loops -ffast-math
```

| Device         | Memory Index  | Integer Index | Floating-Point Index |
|:---------------|--------------:|--------------:|---------------------:|
| UA-MKI   1 GHz |         6.865 |         6.696 |                2.074 |
| UA-MKI 800 MHz |         5.489 |         5.374 |                1.664 |

It should be noted that the USB armory ARM Cortex-A8 CPU includes the VFPLite floating point unit which is not as fast as other ARM FPUs.

## Cryptographic functions

The following tests compare CPU bound execution of cryptographic algorithms
with their hardware accelerated counterparts.

The OpenSSL tests are executed using the standards `openssl speed -evp
<algorithm> -elapsed` command, without and with `-engine afalg`, using the
following version:

```
OpenSSL 1.1.1n  15 Mar 2022
built on: Mon Feb 20 10:04:50 2023 UTC
options:bn(64,32) rc4(char) des(long) aes(partial) blowfish(ptr)
compiler: gcc -fPIC -pthread -Wa,--noexecstack -Wall -Wa,--noexecstack -g -O2 -fdebug-prefix-map=/build/openssl-3a17yR/openssl-1.1.1n=. -fstack-protector-strong -Wformat -Werror=format-security -DOPENSSL_USE_NODELETE -DOPENSSL_PIC -DOPENSSL_CPUID_OBJ -DOPENSSL_BN_ASM_MONT -DOPENSSL_BN_ASM_GF2m -DSHA1_ASM -DSHA256_ASM -DSHA512_ASM -DKECCAK1600_ASM -DAES_ASM -DBSAES_ASM -DGHASH_ASM -DECP_NISTZ256_ASM -DPOLY1305_ASM -DNDEBUG -Wdate-time -D_FORTIFY_SOURCE=2
```

| Device   | Algorithm   | Library | Accel  | 256 bytes | 1024 bytes | 8192 bytes | 65536 bytes | 1048576 bytes |
|:---------|:------------|:--------|:-------|----------:|-----------:|-----------:|------------:|--------------:|
| `UA-MKI` | aes-128-cbc | OpenSSL |   none |    35344k |     36419k |     36866k |      36459k |        31491k |
| `UA-MKI` | aes-128-cbc | OpenSSL | SAHARA |     5323k |     12521k |     21463k |      22391k |          349k |
| `UA-MKI` | sha256      | OpenSSL |   none |    31708k |     48182k |     56737k |      57212k |        47884k |
