# 実行ポリシーを変更せずに使う手法
- [PowerShellの実行ポリシーを変更せずに使う手法](https://mid-v-labo.com/zikkoupolicy-nochange/)

# 外部コマンドの戻り値と標準エラー出力を取得する方法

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


# Log4netを利用

- log4net

log4.net.xml
```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <log4net>
        <appender name="FileAppender" type="log4net.Appender.FileAppender">
            <file value="D:\work\ps-log4net\log\test.log"/>
            <appendToFile value="true"/>
            <layout type="log4net.Layout.PatternLayout">
                <conversionPattern value="%date [%-5level] [%logger] [%username] - %message%newline"/>
            </layout>
            <Encoding value="UTF-8"/>
            <param name="AppendToFile" value="true" />
        </appender>
        <root>
            <level value="ALL"/>
            <appender-ref ref="FileAppender"/>
        </root>
    </log4net>
</configuration>
```
sample
```
$appdir = [System.IO.Path]::GetDirectoryName($myInvocation.MyCommand.Definition) + "\";

#log4netのDLL読み込み
$dllFile = $appdir + "log4net\log4net.dll";
Add-Type -Path $dllFile;

#log4net設定ファイル読み込み
$xmlFile = $appdir + "log4net\log4net.xml";
$configFile = Get-Item $xmlFile;
[log4net.Config.XmlConfigurator]::Configure($configFile);


# ロガーの定義
$logger = [log4net.LogManager]::GetLogger($script:myInvocation.MyCommand.Name);

#log4netでログ出力
$logger.Info("info");
$logger.Debug("debug");
$logger.Warn("warn");
$logger.Error("error");
$logger.Fatal("fatal");

try {
    $a = 1 / 0;
}
catch [Exception] {
    $logger.Error($_.ScriptStackTrace);
    $logger.Error($_.exception);
    throw $_;
}

```

# ファイルのブロックの解除
[ダウンロードしたファイルの「ブロックの解除」を一括で行う方法 2つ](https://wataruf.hatenablog.com/entry/2022/03/27/141500#:~:text=%E3%82%A8%E3%83%A9%E3%83%BC%E3%81%AB%E3%81%AA%E3%82%8B-,%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E5%8D%98%E4%BD%93%E3%81%AE%E3%80%8C%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF%E3%81%AE%E8%A7%A3%E9%99%A4%E3%80%8D%E3%82%92%E8%A1%8C%E3%81%86%E6%96%B9%E6%B3%95,%E3%81%93%E3%82%8C%E3%81%A7%E4%BB%A5%E4%B8%8A%E3%81%A7%E3%81%99%E3%80%82)

