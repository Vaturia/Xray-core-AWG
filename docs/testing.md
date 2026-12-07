# ENV-001 — базовая проверка Xray-core на Windows

## Ревизия и окружение

Дата проверки — 7 декабря 2026 года.

- Рабочая ветка `task/env-001-baseline` создана от `feature/amneziawg` на коммите `56631311481cec080ed459101d193d0b713355e2`. После `git fetch origin` локальная интеграционная ветка обновлена через fast-forward с `919d0ae8eb54b1f4728ce68bef629840b570bb6b`. Это ревизия исходного кода Xray до добавления файлов HARNESS-001. Коммит HARNESS-001 `1449774b3ed31b3130f495d6221eb48c7c993f9c` проверен как предок HEAD.
- Windows 11 Pro 26H2, сборка 26300.9974, Windows PowerShell 5.1.26100.9818. Go 1.27.4, `GOOS=windows`, `GOARCH=amd64`, `GOAMD64=v1`, `CGO_ENABLED=0`, `GOTOOLCHAIN=local`. Исходные `GOFLAGS` и `GOWORK` пусты.
- [go.mod](../go.mod) объявляет модуль `github.com/xtls/xray-core` и Go 1.27. Go разрешает версии зависимостей по `go.mod` и сверяет контрольные суммы по `go.sum`. Проверки используют `-mod=readonly`, а состояние обоих файлов проверяется через Git.
- В `resources/` уже были `geoip.dat` (SHA-256 `d2191fa425bbb9153dba43dd65976f04e7d72125234178f51fac323e003a938e`) и `geosite.dat` (SHA-256 `738b4330f2d620a788d0754ee6978ad3a686da4ba4805b9b4adbf53da386fd5a`). CI восстанавливает эти файлы из кеша geodat.

## Команды

Команда локальной сборки следует [README](../README.md) и собирает пакет `./main` с отключённым CGO. [Release CI](../.github/workflows/release.yml) дополнительно задаёт для Windows amd64 `GOAMD64=v2`, флаги компилятора и метку коммита в бинарнике. [Test CI](../.github/workflows/test.yml) берёт версию Go из `go.mod` и запускает `go test -timeout 1h -v ./...` на Windows, Linux и macOS. В baseline добавлен `-count=1` для фактического выполнения тестов.

Выполнить из корня репозитория в PowerShell.

```powershell
git rev-parse HEAD
git merge-base --is-ancestor 1449774b3ed31b3130f495d6221eb48c7c993f9c HEAD
go version
go env GOOS GOARCH GOAMD64 CGO_ENABLED GOTOOLCHAIN
$run = Join-Path $env:TEMP 'xray-env-001-56631311'
New-Item -ItemType Directory -Force -Path $run | Out-Null
$env:GOCACHE = Join-Path $run 'go-build'
$env:GOTOOLCHAIN = 'local'
$env:CGO_ENABLED = '0'
$xray = Join-Path $run 'xray.exe'

go build -mod=readonly -o $xray -trimpath -buildvcs=false -ldflags="-s -w -buildid=" -v ./main
if ($LASTEXITCODE -eq 0) { & $xray version }
go test -mod=readonly -count=1 -timeout 1h -v ./...
go vet -mod=readonly ./...

git status --short --branch
git diff HEAD --exit-code -- go.mod go.sum
```

## Результаты

Первый запуск с исходным `GOCACHE` (`%LOCALAPPDATA%\go-build`) завершился кодом 1 для сборки, тестов и `go vet`. Go сообщил `Access is denied` при открытии файлов кеша. Причина отказа доступа не установлена. После переноса `GOCACHE` во временный каталог эти ошибки больше не появлялись.

- `go build` завершился с кодом 0. Артефакт лежит в `%TEMP%\xray-env-001-56631311\xray.exe`, SHA-256 `09175af85a2864207f6936bc5ac84218bca439fe20df5ee4a3da21c2f033c479`.
- `xray.exe version` завершился с кодом 0 и вывел `Xray 26.11.9 (Xray, Penetrates Everything.) Custom (go1.27.4 windows/amd64)`.
- `go test ./...` завершился с кодом 1. Прошли 93 пакета, 79 пакетов без тестов, 3 пакета завершились ошибкой.
  - `app/dns`: `TestDOHNameServer` завершился паникой `record not found` после запроса к `1.1.1.1:443`.
  - `testing/scenarios`: `TestDomainSniffing` получил `EOF` после отказа в подключении к `www.github.com:443`.
  - `transport/internet/tls`: `TestECHDial` завершился паникой при запросе к `cloudflare.com/cdn-cgi/trace` с отказом в доступе к сокету.
  - В журнале 14 явных пропусков. `TestCompileRejectsReadFailure` пропущен, поскольку проверяемое ограничение чтения файла здесь не сработало. `TestLeakFiltersAccepted` требует повышения прав для добавления фильтров Windows Filtering Platform. Ещё 12 тестов Google Drive и Яндекс Диска пропущены из-за отсутствия тестовых учётных данных. Паники также прервали выполнение части тестов в упавших пакетах.
- `go vet ./...` завершился с кодом 1. В исходной ревизии 18 диагностик. Недостижимый код в `common/lua/program.go:38` и `proxy/vmess/encoding/commands.go:33,67`, потерянная функция отмены контекста в `app/router/command/command.go:101`, вызов `testing.T.Fatal` из отдельной горутины в `transport/internet/finalmask/tcp_test.go:30` и 13 случаев копирования значений Protobuf с мьютексом в `splithttp`, `masque` и `xdrive`.

Полные журналы повторных запусков находятся в `%TEMP%\xray-env-001-56631311` под именами `build-isolated.log`, `test-isolated.log` и `vet-isolated.log`. Подробный журнал тестов содержит сгенерированный тестовый закрытый ключ.

### Повторная проверка сетевых тестов

Из того же окружения с сетевым доступом вне песочницы повторно выполнена команда ниже. Журнал сохранён в `test-network.log` в том же временном каталоге.

```powershell
go test -mod=readonly -count=1 -timeout 1h -v ./app/dns ./testing/scenarios ./transport/internet/tls
```

Команда завершилась с кодом 1. Пакеты `testing/scenarios` (269,049 с) и `transport/internet/tls` (10,907 с) прошли, включая `TestDomainSniffing` и `TestECHDial`. В `app/dns` прошёл `TestDOHNameServer`, но пакет завершился ошибкой в `TestQUICNameServer`. Запрос к `quic://dns.adguard-dns.com` закончился паникой `app/dns: record not found` через 2 секунды. Причина отсутствия DNS-ответа в этом прогоне не установлена.

## Побочный эффект тестирования

[`TestGenerate`](../common/protocol/tls/cert/cert_test.go#L17) вызывает `generate(nil, true, true, "ca")`. Тест генерирует самоподписанный корневой сертификат с истечением срока действия через три часа и соответствующий закрытый ключ. Он печатает оба значения в JSON и записывает их в PEM в относительные файлы `ca.crt` и `ca.key`. При запуске через `go test ./...` они появляются в каталоге пакета `common/protocol/tls/cert`. Тест оставляет файлы после завершения, а `os.Create` при новом запуске обрезает существующие одноимённые файлы перед записью.

Эта пара в каталоге пакета — выходные артефакты теста. Поиск по репозиторию не выявил потребителей этих конкретных путей или использования пары как тестовых входных данных. Рабочий код вызывает общий генератор сертификатов или читает файлы по путям, указанным в конфигурации. Правила `*.crt` и `*.key` в [.gitignore](../.gitignore) скрывают оба артефакта при обычном `git status`. Файлы обнаружены через `git status --short --ignored -- common/protocol/tls/cert`, а сохранённый журнал подтверждает прохождение `TestGenerate`.

Для будущего baseline без правки исходников полный прогон можно выполнять в отдельной временной копии ревизии без существующих ключей. Для постоянного исправления предлагается передавать `filepath.Join(t.TempDir(), "ca")` как префикс вывода и отключить печать JSON с ключом либо проверять её в буфере, если этот формат требуется покрыть тестом. `t.TempDir()` изолирует выходные файлы и удаляет их после теста.

## Границы проверки

Baseline относится к локальному Windows amd64 с CGO=0. Сборки для Windows 7, Windows 386 и ARM64, прогоны под Linux и macOS, а также отдельные CI-проверки форматирования и генерации Protobuf находятся за пределами ENV-001. [Сборка для Windows 7](../.github/workflows/release-win7.yml) использует отдельный патченный Go SDK.

## Проверка объёма изменений

После тестов `git status --porcelain=v1 -b --untracked-files=all` показал `docs/testing.md` как единственный новый неигнорируемый файл. Дополнительная проверка с `--ignored` выявила описанную выше тестовую пару в каталоге пакета. `git diff HEAD --exit-code -- go.mod go.sum` и `git diff --check` завершились с кодом 0. Локальная `main` сверена с исходным значением `b70a11597150d45d6c677a013ceba98a6efdefb6`. Бинарник, кеш сборки и журналы сохранены во временном каталоге.
