# picoCTF - repetitions Writeup

[日本語] | [English](#english)

## 日本語 (Japanese)

### 問題概要
picoCTFのGeneral Skillsカテゴリにある問題「repetitions」の解法です。
この問題は、ダウンロードしたファイル（`enc_flag`）に対して、Base64デコードを複数回（ネストして）繰り返すことでフラグが隠されている暗号を解読する問題です。

### 解法手順
手動で何度もデコードする手間を省くため、Linux（WSL）のターミナル上で、フラグの形式（`picoCTF{`）が出現するまで自動でBase64デコードを繰り返すループ処理を実行しました。

#### 実行コマンドと結果
```bash
user@DESKTOP:~\$ wget https://artifacts.picoctf.net/c/477/enc_flag
--2026-07-09 17:28:27--  https://artifacts.picoctf.net/c/477/enc_flag
Resolving artifacts.picoctf.net (artifacts.picoctf.net)... 143.204.80.106, 143.204.80.95, 143.204.80.64, ...
Connecting to artifacts.picoctf.net (artifacts.picoctf.net)|143.204.80.106|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 349 [application/octet-stream]
Saving to: ‘enc_flag’

enc_flag                      100%[=================================================>]     349  --.-KB/s    in 0s

2026-07-09 17:28:28 (247 MB/s) - ‘enc_flag’ saved [349/349]

user@DESKTOP:~\$ cat enc_flag
VmpGU1EyRXlUWGxTYmxKVVYwZFNWbGxyV21GV1JteDBUbFpPYWxKdFVsaFpWVlUxWVZaS1ZWWnVh
RmRXZWtab1dWWmtSMk5yTlZWWApiVVpUVm10d1VWZFdVa2RpYlZaWFZtNVdVZ3BpU0VKeldWUkNk
MlZXVlhoWGJYQk9VbFJXU0ZkcVRuTldaM0JZVWpGS2VWWkdaSGRXCk1sWnpWV3hhVm1KRk5XOVVW
VkpEVGxaYVdFMVhSbHBWV0VKVVZGWmFWMDVHV2tkYVNHUlZDazFyY0ZkVWJGWlhZVlpLU0dWRlZs
aGkKYlRrelZERldUMkpzUWxWTlJYTkxDZz09Cg==

user@DESKTOP:~ flag=(cat enc_flag); while ! echo "flag" | grep -q "picoCTF"; do flag=(echo "flag" | base64 -d); done; echo "flag"
[picoCTF FLAG HIDDEN]
```

### 解説
1. `cat enc_flag` で確認した文字列は末尾が `==` で終わる典型的なBase64形式ですが、1回デコードしただけではフラグになりません。
2. 上記の `while` ループコマンドを使うことで、「文字列の中に `picoCTF{` が見つかるまで、Base64デコード（`base64 -d`）を自動で何度も繰り返す」という処理を行い、効率的にフラグを抽出しました。

---

## English

### Challenge Description
This is a writeup for the "repetitions" challenge in the General Skills category on picoCTF.
The challenge requires decoding the downloaded file (`enc_flag`) which has been Base64-encoded multiple times (nested encoding).

### Solution
Instead of decoding manually multiple times, a bash loop script was executed in the Linux (WSL) terminal to automatically repeat the Base64 decoding process until the standard flag format (`picoCTF{`) was found.

#### Commands & Terminal Output
```bash
user@DESKTOP:~\$ wget https://artifacts.picoctf.net/c/477/enc_flag
--2026-07-09 17:28:27--  https://artifacts.picoctf.net/c/477/enc_flag
Resolving artifacts.picoctf.net (artifacts.picoctf.net)... 143.204.80.106, 143.204.80.95, 143.204.80.64, ...
Connecting to artifacts.picoctf.net (artifacts.picoctf.net)|143.204.80.106|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 349 [application/octet-stream]
Saving to: ‘enc_flag’

enc_flag                      100%[=================================================>]     349  --.-KB/s    in 0s

2026-07-09 17:28:28 (247 MB/s) - ‘enc_flag’ saved [349/349]

user@DESKTOP:~\$ cat enc_flag
VmpGU1EyRXlUWGxTYmxKVVYwZFNWbGxyV21GV1JteDBUbFpPYWxKdFVsaFpWVlUxWVZaS1ZWWnVh
RmRXZWtab1dWWmtSMk5yTlZWWApiVVpUVm10d1VWZFdVa2RpYlZaWFZtNVdVZ3BpU0VKeldWUkNk
MlZXVlhoWGJYQk9VbFJXU0ZkcVRuTldaM0JZVWpGS2VWWkdaSGRXCk1sWnpWV3hhVm1KRk5XOVVW
VkpEVGxaYVdFMVhSbHBWV0VKVVZGWmFWMDVHV2tkYVNHUlZDazFyY0ZkVWJGWlhZVlpLU0dWRlZs
aGkKYlRrelZERldUMkpzUWxWTlJYTkxDZz09Cg==

user@DESKTOP:~ flag=(cat enc_flag); while ! echo "flag" | grep -q "picoCTF"; do flag=(echo "flag" | base64 -d); done; echo "flag"
[picoCTF FLAG HIDDEN]
```

### Explanation
1. The string inside `enc_flag` ends with `==`, indicating it is Base64 encoded, but a single conversion does not reveal the flag.
2. The `while` loop script automates the process by checking for the string `picoCTF{` and repeatedly piping the output into `base64 -d` until the nested layers are fully decoded, successfully retrieving the flag.
