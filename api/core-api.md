# Core API

Core API предназначен для взаимодействия Core модуля с фреймворками. Реализовано в пакете `evm.dmc.core.api` модуля DMC-api.

Для работы каждый фреймворк должен поддерживать REST API с базовым путем `<ip>:<port>/dmcapi/`

При включении фреймворк должен зарегестрировать себя, оправив в core сообщение RegisterFrameworkRequest. 

## RegisterFrameworkRequest

Уведомляет core о доступности фреймворка.

```json
{
 	"TBD": "TBD"   
}
```