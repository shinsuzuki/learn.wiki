# 参考リンク

- [コンテナ／Kubernetesの脆弱性、機密情報、設定間違いが分かるOSS「Trivy」徹底解説～もうイメージスキャンだけとは言わせない](https://atmarkit.itmedia.co.jp/ait/articles/2206/24/news011.html)
- [実践的な「Trivy」利用方法～「VSCode」によるスキャンからCI/CDパイプライン、「Trivy Operator」による継続的なスキャン～](https://atmarkit.itmedia.co.jp/ait/articles/2207/25/news015.html)
- [開発に使える脆弱性スキャンツール](https://engineers.ntt.com/entry/2022/12/07/113602)


# ファイルに対して動かしてみた。

<img width="1503" height="868" alt="image" src="https://github.com/user-attachments/assets/cdc69ffa-798c-49c5-8c10-4a331d54caaa" />

<img width="1301" height="481" alt="image" src="https://github.com/user-attachments/assets/13679220-ea65-4285-a47a-759ea4b1c980" />

# sample
```cmd

<trivy_check.bat>
rem ---- filesystemを対象
trivy fs .

rem ---- rootfs
trivy rootfs .

rem ---- configを対象、レベルを設定、ログに出力(JSON)
trivy config ./targets -s HIGH,CRITICAL
rem trivy config ./targets -s HIGH,CRITICAL -o check_result.json --format json


<バッチを実行>
PS C:\...\trivy-test>.\trivy_check.bat
2025-10-02T00:22:14+09:00       INFO    [misconfig] Misconfiguration scanning is enabled
2025-10-02T00:22:15+09:00       INFO    Detected config files   num=2

Report Summary

┌─────────────────┬────────────┬───────────────────┐
│     Target      │    Type    │ Misconfigurations │
├─────────────────┼────────────┼───────────────────┤
│ Dockerfile      │ dockerfile │         1         │
├─────────────────┼────────────┼───────────────────┤
│ deployment.yaml │ kubernetes │         3         │
└─────────────────┴────────────┴───────────────────┘
Legend:
- '-': Not scanned
- '0': Clean (no security findings detected)


Dockerfile (dockerfile)
=======================
Tests: 20 (SUCCESSES: 19, FAILURES: 1)
Failures: 1 (HIGH: 1, CRITICAL: 0)

AVD-DS-0002 (HIGH): Specify at least 1 USER command in Dockerfile with non-root user as argument
════════════════════════════════════════
Running containers with 'root' user can lead to a container escape situation. It is a best practice to run containers as non-root users, which can be done by adding a 'USER' statement to the Dockerfile.

See https://avd.aquasec.com/misconfig/ds002
────────────────────────────────────────
  :
  :
```

