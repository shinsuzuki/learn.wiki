# 参考リンク

- [PowerShell:外部コマンドの戻り値と標準エラー出力を取得する方法](https://ameblo.jp/consa-spo/entry-12568007651.html)

- Invoke-WebRequestのレスポンスをオブジェクトで参照

```ps1
$res = Invoke-WebRequest -Method Get -Uri "https://localhost:7134/api/Home/BooleanResponse"
Write-Host $res.StatusCode
Write-Host $res.Content

$obj = ConvertFrom-Json $res.Content
Write-Host $obj.isSuccess
$result = $obj.data.isExist

if ($result) {
    Write-Host "The result is true, the test passed."
}
else {
    Write-Host "The result is false, the test failed."
}
```

```ps1
> .\result_check.ps1
200
{"isSuccess":true,"data":{"id":1,"message":"Success API","isExist":false}}
True
The result is false, the test failed.
```